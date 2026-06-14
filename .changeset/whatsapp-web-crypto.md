---
"@chat-adapter/whatsapp": minor
---

Verify webhook signatures with the Web Crypto API (`globalThis.crypto.subtle`) instead of `node:crypto`, so the adapter no longer imports any Node built-ins and can run on edge runtimes. The protected `verifySignature` method is now async (returns `Promise<boolean>`).
</content>
</invoke>
