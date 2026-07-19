# How Versioning Works in NodeJS

## Semantic Versioning (SemVer)

**Format:** `MAJOR.MINOR.PATCH`

- **MAJOR** → Breaking changes.
    
- **MINOR** → New features (backward compatible).
    
- **PATCH** → Bug fixes & security fixes.
    

Example:

```
4.18.3

MAJOR -> 4
MINOR -> 18
PATCH -> 3
```

- Latest PATCH for `4.18.x` → `4.18.5`
    
- Latest MINOR for `4.x` → `4.19.1`
    
- Next MAJOR → `5.x.x`
    

---

## Caret (`^`)

**Definition:** Locks the MAJOR version; allows automatic MINOR & PATCH updates.

Example:

```json
"express": "^4.18.2"
```

Can update to:

```
4.18.3
4.18.4
4.18.5
4.19.1
```

Cannot update to:

```
5.0.0
```

**Remember:** `^ = Install all recommended (MINOR) & bug/security (PATCH) updates automatically until the next MAJOR release.`

## Tilde (`~`)

**Definition:** Locks the MAJOR & MINOR versions; allows only PATCH updates.

Example:

```json
"express": "~4.18.2"
```

Can update to:

```text
4.18.3
4.18.4
4.18.5
```

Cannot update to:

```text
4.19.0
4.19.1
5.0.0
```

**Remember:** `~ = Install only bug/security (PATCH) updates automatically.`


![[Pasted image 20260712031523.png]]

![[Pasted image 20260712031510.png]]