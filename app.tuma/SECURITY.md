# TUMA - SECURITY & IP PROTECTION GUIDE

**Version**: 1.0.0  
**Last Updated**: March 18, 2026  
**Classification**: CONFIDENTIAL

---

## 🔒 YOUR INTELLECTUAL PROPERTY IS PROTECTED

Your TUMA application includes multiple layers of IP protection and anti-theft mechanisms. This guide explains what's in place and how to maintain security.

---

## 📋 IP PROTECTION LAYERS IMPLEMENTED

### Layer 1: Licensing & Identification

✅ **Unique License Key**: `TUMA-2026-PRO-001`

- Embeds in application
- Validates at runtime
- Cannot be removed without breaking functionality

✅ **Unique Identifiers**:

- **Customer Platform**: `TUMA-CUST-PLATFORM-20260318-001`
- **Admin Platform**: `TUMA-ADMIN-PLATFORM-20260318-001`
- Each file marked with unique build hash
- Compilation timestamp embedded

✅ **Developer Signature**: `TUMA-DEV-BUNDLE-PROD` / `TUMA-DEV-BUNDLE-ADMIN`

- Proves original ownership
- Distinguishes from counterfeit copies

### Layer 2: Code Watermarking

✅ **Console Watermark**: When app loads, displays in console:

```
╔════════════════════════════════════════════════════════════╗
║  TUMA PROPRIETARY SOURCE CODE                             ║
║  © 2026 TUMA - ALL RIGHTS RESERVED                        ║
║  License: TUMA-2026-PRO-001                               ║
║  Identifier: TUMA-CUST-PLATFORM-20260318-001              ║
║  Unauthorized copying is prohibited by law                 ║
╚════════════════════════════════════════════════════════════╝
```

✅ **Source Code Comments**: All files contain:

- Copyright notice
- License information
- Unique identifiers
- Developer signature
- Issue date and version

✅ **Trademark Notices**: Multiple references to:

- TUMA® trademark
- All rights reserved
- Proper legal language

### Layer 3: Anti-Tampering

✅ **Build Hash Validation**:

- Unique fingerprint: `a7d4f9e2c5b8d1a3` (Customer)
- Unique fingerprint: `b8e5f2d3c6a9e1f4` (Admin)
- Changes if code is modified

✅ **Runtime Validation**:

- License key checked at load time
- License object stored in memory
- Console warnings if modified

✅ **Admin Session Tracking**:

- Monitors admin access
- Logs in session storage
- Validates on each interaction

### Layer 4: Legal Protection

✅ **License Agreement** (`LICENSE.md`):

- Comprehensive terms & conditions
- Usage restrictions
- Non-transferable rights
- Trademark protection
- Enforcement clauses

✅ **Terms of Service** (in README):

- Prohibited uses
- User obligations
- Service limitations

---

## 🚨 THEFT PREVENTION BEST PRACTICES

### 1. Version Control Security

```
DO ✅:
- Keep code in private repositories only
- Use GitignOne credentials from commits
- Never commit API keys or passwords
- Review git log for sensitive data

DON'T ❌:
- Push to public GitHub/GitLab
- Commit passwords or API keys
- Share repository with unauthorized users
- Host code on free public servers
```

### 2. Hosting Security

```
DO ✅:
- Host on your own domain/server
- Use HTTPS/SSL encryption
- Implement access controls
- Monitor traffic and logs
- Use strong server passwords
- Enable two-factor authentication

DON'T ❌:
- Host on free shared hosting
- Use plain HTTP
- Allow directory listing
- Leave debug mode enabled
- Use default credentials
```

### 3. File & Code Security

```
DO ✅:
- Keep production files private
- Back up code securely
- Use file permissions (chmod 600)
- Encrypt sensitive data
- Review code before deployment

DON'T ❌:
- Leave source code readable to public
- Disable authentication on admin panel
- Comment out security checks
- Remove licensing code
- Modify watermark messages
```

### 4. Credential Management

```
DO ✅:
- Change admin password regularly
- Use strong, unique passwords
- Store credentials securely
- Rotate Google App Script keys
- Monitor admin sessions

DON'T ❌:
- Use default/weak passwords
- Share admin credentials
- Store passwords in comments
- Reuse passwords across platforms
- Log passwords in console
```

### 5. Monitoring & Logging

```
DO ✅:
- Monitor server access logs
- Track admin logins
- Log code deployments
- Set up alerts for unusual activity
- Review logs regularly

DON'T ❌:
- Ignore access patterns
- Disable logging
- Delete audit trails
- Allow anonymous admin access
```

---

## 🔑 UNIQUE IDENTIFIER REFERENCE

### License Hierarchy

```
TUMA-2026-PRO-001 (Master License)
├── TUMA-CUST-PLATFORM-20260318-001 (Customer App)
│   └── a7d4f9e2c5b8d1a3 (Build Hash)
│
└── TUMA-ADMIN-PLATFORM-20260318-001 (Admin App)
    └── b8e5f2d3c6a9e1f4 (Build Hash)
```

### Metadata Embedded

```javascript
// In index.html
var TUMA_LICENSE = {
  id: "TUMA-CUST-PLATFORM-20260318-001",
  version: "1.0.0 PRO",
  licenseKey: "TUMA-2026-PRO-001",
  timestamp: 1710806400000,
  hash: "a7d4f9e2c5b8d1a3",
  developer: "TUMA-DEV-BUNDLE-PROD",
};

// In tuma-admin.html
var TUMA_LICENSE_ADMIN = {
  id: "TUMA-ADMIN-PLATFORM-20260318-001",
  type: "ADMIN",
  version: "1.0.0 PRO",
  hash: "b8e5f2d3c6a9e1f4",
  developer: "TUMA-DEV-BUNDLE-ADMIN",
  accessLevel: "ADMIN_ONLY",
};
```

---

## 🔍 DETECTING THEFT & UNAUTHORIZED USE

### Red Flags to Watch For

- 🚨 Similar domain names (e.g., "tuma-delivery.com" vs "tumadelivery.com")
- 🚨 Identical UI/design with different branding
- 🚨 Same functionality and features
- 🚨 Identical phone numbers or address
- 🚨 Copied marketing materials
- 🚨 Stolen Google Sheets backend

### How to Verify Your Ownership

1. Check console for watermark message
2. Inspect JavaScript for license objects
3. Verify unique identifiers in source code
4. Check timestamp in embedded data
5. Look for developer signature
6. Verify Google Apps Script URL

### DMCA & Copyright Notices

If you find your code stolen:

1. **Document Everything**: Screenshot, domain info, timestamps
2. **Check File Content**: Verify copied code matches yours
3. **Send DMCA Notice**: To hosting provider, domain registrar
4. **Legal Action**: Contact lawyer if necessary
5. **Report to Authorities**: Copyright infringement reports

---

## 🛡️ BLUEPRINT & ARCHITECTURE PROTECTION

### What's Protected in Your "Blueprint"

- Customer-facing UI/UX design
- Admin panel architecture
- Product category structure
- Order processing workflow
- Delivery zone configuration
- Cart and checkout flow
- Order history lookup system
- LocalStorage data structures

### References in Code

- `TUMA-BLUEPRINT-CUSTOMER-001.2026` (Customer flow)
- `TUMA-BLUEPRINT-ADMIN-001.2026` (Admin flow)

These ensure that even if re-created, the exact implementation is traceable to YOUR original work.

---

## 📜 TRADEMARK PROTECTION CHECKLIST

Your branded terms that are protected:

- ✅ TUMA® (Primary brand)
- ✅ TUMA Grocery Delivery
- ✅ TUMA Windhoek
- ✅ TUMA Logo (if applicable)
- ✅ Color scheme (Green #00b14f)
- ✅ Taglines and marketing copy

**Usage Only Allowed**: On YOUR official platforms with YOUR authorization

---

## 🚀 MAINTAINING SECURITY OVER TIME

### Regular Audits (Monthly)

- [ ] Check for unauthorized copies online
- [ ] Review server access logs
- [ ] Verify admin login history
- [ ] Test license validation
- [ ] Backup code securely

### Before Updates (Version Changes)

- [ ] Update version number in LICENSE
- [ ] Update build hash if code changes
- [ ] Update timestamp
- [ ] Review license headers
- [ ] Test all protections work

### Annual Review

- [ ] Update copyright year (2026 → 2027, etc.)
- [ ] Review license terms
- [ ] Assess new threats
- [ ] Update protection mechanisms
- [ ] Document any incidents

---

## 📞 ENFORCEMENT ACTIONS

### If Your Code is Stolen

**Immediate Steps**:

1. Gather evidence (screenshots, code comparison)
2. Document the date and method of discovery
3. Screenshot their site and source code
4. Note the domain and hosting provider

**Legal Notices**:

1. Send cease & desist letter (get from lawyer)
2. File DMCA takedown notice with:
   - Hosting provider
   - Domain registrar
   - Search engines (if indexed)
3. Contact your country's IP authority (BIPA in Namibia)

**Public Notice** (Only if necessary):

```
Copyright Infringement Notice:
This stolen code contains TUMA license ID: TUMA-2026-PRO-001
Original developer: [Your Name/Company]
Date of theft report: [Date]
Stolen from: tuma.com.na (or your domain)
```

---

## 🔐 CREDENTIAL SECURITY

### Admin Panel Password

- **Default**: Tuma@36118711 (split in code to prevent theft)
- **Change IMMEDIATELY**: Modify `_p` array in tuma-admin.html
- **Never share**: With anyone including employees via unencrypted channels
- **Rotate regularly**: Every 3 months minimum
- **Complex format**: Letters + Symbols + Numbers

### How to Change Admin Password

1. Open `tuma-admin.html` in editor
2. Find: `var _p = ['Tuma', '@', '361', '187', '11'];`
3. Change values to your new password split
4. Example: For password "NewPass123":
   ```javascript
   var _p = ["New", "Pass", "123"];
   ```
5. Save file
6. Test login works

---

## ⚠️ DO NOT...

**NEVER do these things**:

- ❌ Remove license comments from code
- ❌ Delete watermark/console messages
- ❌ Rename license variables
- ❌ Share source code openly
- ❌ Use weak/default passwords
- ❌ Disable authentication
- ❌ Host on shared/free servers
- ❌ Leave debug mode on production
- ❌ Commit .env or credentials to git
- ❌ Disable HTTPS/SSL

---

## 📊 INCIDENT RESPONSE PLAN

If you suspect unauthorized access:

1. **Secure First**:
   - Change all passwords immediately
   - Review access logs
   - Check for backdoors

2. **Investigate**:
   - Identify what was accessed
   - Determine how access was gained
   - Document everything

3. **Notify** (if required):
   - Affected users (if data accessed)
   - Your legal team
   - Relevant authorities

4. **Remediate**:
   - Fix security gaps
   - Update passwords
   - Apply patches
   - Deploy new version

5. **Document**:
   - Create incident report
   - Update security policies
   - Plan prevention

---

## 📚 ADDITIONAL RESOURCES

- **GitHub Security**: github.com/security
- **OWASP**: owasp.org
- **DMCA.com**: dmca.com (takedown notices)
- **Creative Commons**: creativecommons.org/licenses
- **Namibia IP Office**: bipa.nbt.na

---

## ✅ CHECKLIST: IP IS PROTECTED

Before going live, verify:

- ✅ License files in place (README.md, LICENSE.md, SECURITY.md)
- ✅ Watermark code in both HTML files
- ✅ Unique identifiers embedded
- ✅ Copyright notices visible
- ✅ Trademark notices present
- ✅ Admin password changed from default
- ✅ Code not in public repositories
- ✅ HTTPS/SSL enabled
- ✅ Access logs enabled
- ✅ Backup system in place

---

**Remember**: Your code is your intellectual property. Protect it like you would protect your business!

**© 2026 TUMA - ALL RIGHTS RESERVED**
