# fehen-exp-audit design notes

These design notes explain why fehen-exp-audit keeps its exp audit report sorted, small and free of runtime dependencies.

Goal: exp audit for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret, so this case is handled explicitly.
