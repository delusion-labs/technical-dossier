# Gioielleria Cheope — Monorepo Architecture & Applied Cryptography

**Client:** Gioielleria Cheope (Benevento, Italy)  
**Architect & Sole Author:** Frederico Fernando Murino Nogueira  
**Live Staging Environment (EU — Fly.io Frankfurt):** [https://cheope-stage1.fly.dev](https://cheope-stage1.fly.dev)  
**Source Footprint:** `155` files · `21.559` LOC *(TypeScript, Next.js 15 App Router, Drizzle ORM, PostgreSQL, `pg-boss`)*  
**Private Client Repository:** `github.com/delusion-labs/cheope` · **Reference Commit:** `6b8b33b5407fa779ab90e15fb649e70049588ba7`

> The full source repository is kept private for client data protection and commercial confidentiality. Below is the verified monorepo topology, security architecture, and a non-proprietary cryptographic module excerpt.

---

## 1. Monorepo Architecture (9 Components)

| App / Package | Architectural Responsibility |
| :--- | :--- |
| `apps/web` | Next.js 15 App Router POS & back-office (`/one/cassa`, `/one/magazzino`, `/one/lab`, `/one/pietre`, `/one/clienti`, `/one/chiusura`, `/one/quotazioni`, `/one/maison`, `/one/setup`) + webhooks |
| `apps/api` | Standalone Hono HTTP service (`/healthz`, `/v1/catalog`, `/webhooks/shopify`) |
| `apps/worker` | PostgreSQL `pg-boss` background worker (Shopify inventory sync, WhatsApp notifications, transactional outbox relay) |
| `packages/domain` | Pure business logic: pricing, spot-metal valuation, margin guardrails, ZPL/CODE128 labels, RBAC, `scrypt` PIN auth, `AES-256-GCM` secret sealing |
| `packages/db` | Drizzle ORM PostgreSQL schema (`0001`–`0011` migrations), transactional stock/cashier hardening, integration test suite |
| `packages/ui` | Shared React UI primitives and Android PDA barcode scanner component (`BarcodeScanField`) |
| `packages/integrations` | HMAC-verified Shopify Admin/Webhook & WhatsApp Cloud API clients |
| `packages/jobs` | Shared `pg-boss` queue contracts and typed asynchronous job payloads |
| `packages/config` | Typed environment validation and shared configuration helpers |

---

## 2. Security, GDPR Data Protection & Disaster Recovery

- **Operator Authentication:** Per-operator PINs hashed with `scrypt` + brute-force lockout protection and `HMAC`-signed session tokens.
- **Application-Layer Encryption (`AES-256-GCM`):** Sensitive customer PII and third-party integration credentials encrypted with per-record 12-byte random IVs and 16-byte authentication tags (`packages/domain/src/crypto/secret-box.ts`).
- **Encrypted Store Backup (`.cheope-backup.enc`):** Full PostgreSQL database and workshop photo archives exported into an `AES-256-GCM` encrypted bundle for rapid disaster recovery across either Fly.io cloud or on-premise Docker appliance + Caddy HTTPS reverse proxy / Cloudflare Tunnel.

---

## 3. Verbatim Cryptographic Excerpt (`packages/domain/src/crypto/secret-box.ts`)

```ts
import { createCipheriv, createDecipheriv, createHash, randomBytes } from "node:crypto";

function deriveKey(material: string): Buffer {
  return createHash("sha256").update(`cheope-secret-box:v1:${material}`).digest();
}

export type SealedSecret = { ciphertext: string; iv: string };

export function sealSecret(plaintext: string, material: string): SealedSecret {
  const key = deriveKey(material);
  const iv = randomBytes(12);
  const cipher = createCipheriv("aes-256-gcm", key, iv);
  const enc = Buffer.concat([cipher.update(plaintext, "utf8"), cipher.final()]);
  const tag = cipher.getAuthTag();
  return {
    ciphertext: Buffer.concat([enc, tag]).toString("base64url"),
    iv: iv.toString("base64url"),
  };
}

export function openSecret(sealed: SealedSecret, material: string): string {
  const key = deriveKey(material);
  const iv = Buffer.from(sealed.iv, "base64url");
  const buf = Buffer.from(sealed.ciphertext, "base64url");
  if (buf.length < 17) throw new Error("ciphertext too short");
  const tag = buf.subarray(buf.length - 16);
  const data = buf.subarray(0, buf.length - 16);
  const decipher = createDecipheriv("aes-256-gcm", key, iv);
  decipher.setAuthTag(tag);
  return Buffer.concat([decipher.update(data), decipher.final()]).toString("utf8");
}
```

