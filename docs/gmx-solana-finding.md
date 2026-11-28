# GMTrade (`gmx-solana`) Security Audit Notes

**Repository:** `https://github.com/gmsol-labs/gmx-solana` (`HEAD` `fd7cedbd`, 2026-11-01)  
**Deployed Programs (Solana Mainnet):**
- `gmsol-store`: `Gmso1uvJnLbawvw7yezdfCDcPydwW2s2iqG3w6MDucLo`
- `gmsol-liquidity-provider`: `LPMWczEVgXyQ3979XaqqEttanCXmYGvtJqPVtw1PvC8`
- `gmsol-treasury`: `GTuvYD5SxkTq4FLG6JV1FQ5dkczr1AfgDcBHaFsBdtBg`

**Bounty Context:** Immunefi `gmtrade` — 10% of Treasury (`4tf9zEjvj2BUR9ZaAr53sQdULDWGGpJTr2zngSrmjtN6` = `258,052.66 USDC`, effective cap ~\$25,805). 11 prior audit reports in `gmsol-labs/gmx-solana-audits` (10 Zenith reports through Oct 9, 2026 + 1 Sherlock contest report).

---

## 1. Post-Audit Diff (`8af1e70c..fd7cedbd`, Oct 9 – Nov 1, 2026)

### 1.1 GT Exchange Close-to-Rent-Receiver & Delegated V2 Exchange (`gt_delegation.diff`)
- **Files:** `programs/store/src/instructions/gt.rs`, `programs/store/src/states/gt.rs`, `programs/store/src/states/user.rs`, `programs/treasury/src/instructions/gt_bank.rs`
- **What changed:**
  1. `GtExchange` (`states/gt.rs:584-696`) replaced 32 bytes of `reserved_1` with `rent_receiver: Pubkey`. `GtExchange::rent_receiver(&self)` falls back to `&self.owner` when `self.rent_receiver == Pubkey::default()` (preserving compatibility with V1 exchange accounts initialized before the upgrade).
  2. `RequestGtExchangeV2` (`instructions/gt.rs:367-498`) allows either `owner` or a registered `delegate` (`user.gt().spend_allowance(authority.key, required_gt_amount)` in `states/user.rs:428-437`) to open a `GtExchange` account funded by `payer`, setting `exchange.rent_receiver = rent_receiver.key()`.
  3. `CloseGtExchangeV2` (`instructions/gt.rs:610-690`) is gated by `only_gt_controller`, verifies `exchange.rent_receiver() == rent_receiver.key`, closes the account to `rent_receiver`, and calls `store.gt_mut().revoke_from_vault_for_close(amount, is_paid)` to restore burned/minted GT tracking when `is_executed == false`.
- **Hypotheses tested & why they do not yield a payable bug:**
  - *Can an attacker close someone else's V2 exchange to steal rent or burn GT?* No: `close_gt_exchange_v2` in `programs/store/src/lib.rs:2659` is gated by `#[access_control(ctx.accounts.validate())]`, which enforces `only_gt_controller` (`RoleKey::GT_CONTROLLER`).
  - *Can a delegate underflow allowance or spend another user's GT?* No: `UserGtState::spend_allowance` (`states/user.rs:428-437`) checks `self.delegate == *delegate` and uses `checked_sub(amount)`.
  - *Design quirk (non-payable / informational):* `CompleteGtExchange` in `programs/treasury/src/instructions/gt_bank.rs:284-429` still CPIs V1 `gmsol_store::cpi::close_gt_exchange` (`gt_bank.rs:407-417`), which enforces `exchange.rent_receiver() == owner.key` (`instructions/gt.rs:557-562`). If a V2 exchange is created with `rent_receiver != owner`, `complete_gt_exchange` reverts with `RentReceiverMismatched` unless closed via `close_gt_exchange_v2`. Similarly, if an unexecuted V2 exchange is cancelled via `close_gt_exchange_v2`, the delegate's spent `allowance` is not refunded (`owner` can reset it via `grant_gt_exchange_allowance`). Both are design behaviors without theft or permanent lock of user funds.

### 1.2 Builder Fee Integration & Insolvent Fee Preemption
- **Files:** `programs/store/src/instructions/builder_fee.rs`, `programs/store/src/ops/order.rs`, `crates/model/src/action/decrease_position/mod.rs`, `crates/model/src/action/decrease_position/collateral_processor.rs`
- **What changed & invariants verified:**
  1. **Unpaid fee GT minting fix (`decrease_position/mod.rs:175-187, 461-466`, `collateral_processor.rs:520-571`):**
     - `PositionFees::base_position_fees` initializes `paid_order_and_borrowing_fee_value` up front before the collateral waterfall runs.
     - If an insolvent close runs out of collateral at `InsolventCloseStep::Funding` or `InsolventCloseStep::Pnl`, `pay_for_fees_excluding_funding` is skipped. `insolvency_preempted_fee_collection` (`decrease_position/mod.rs:175-187`) detects this and calls `fees.clear_uncollected_fees_excluding_funding()` so `paid_order_and_borrowing_fee_value` is zeroed and no GT is minted against uncollected fees.
     - If insolvency happens inside `pay_for_fees_excluding_funding` (`collateral_processor.rs:551-570`), the partial-payment branch credits whatever remains to the pool and calls `fees.clear_uncollected_fees_excluding_funding()`, also zeroing `paid_order_and_borrowing_fee_value`.
  2. **Builder fee bypass via `CollateralToPnlToken` (`ops/order.rs:1974-1997`):**
     - `estimate_builder_fee_for_collateral_withdrawal` rejects `DecreasePositionSwapType::CollateralToPnlToken` whenever `builder_fee_factor != 0` (`CoreError::BuilderFeeSwapTypeNotAllowed`), preventing a trader from moving 100% of collateral output into `secondary_output_amount` before the builder fee is charged on `final_output_token`.
     - `clamp_builder_fee_amount` (`ops/order.rs:1624-1639`) caps the decrease builder fee to `output_amount` (or `output_amount + secondary_output_amount` iff `final_output_token == secondary_output_token`), so settlement from the order's escrow never underflows.
     - On increase orders (`ops/order.rs:1917-1934`), `add_builder_fee_to_excluding_amounts` adds `charge.paid_amount` to the collateral side's `excluding_amount` before `validate_market_balances`, matching the tokens that leave the market vault to the order escrow at settlement.

---

## 2. Core Program Subsystems Audited Line-by-Line
