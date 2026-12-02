# Google Dorking Playbook (Defensive / Authorized Use)

> **Scope rule:** Only run these against domains and assets **you own or have written permission to test** (your company, a client under contract, or a bug bounty program within its stated scope).
> Searching Google is legal. Opening, downloading or using exposed credentials or personal data on systems you don't own can break computer misuse laws.
> If you find a real exposure on someone else's site, **report it** (security.txt, security@ email, or their bug bounty / disclosure page). Don't use or share the data.

**How to use:** Replace `example.com` with your domain (find/replace in your editor). Every dork is scoped with `site:` so results stay on your own assets.

---

## 0. Operator Cheat Sheet

| Operator | Meaning | Example |
|---|---|---|
| `site:` | Limit to a domain | `site:example.com` |
| `inurl:` | Word in the URL | `inurl:admin` |
| `intitle:` | Word in page title | `intitle:"index of"` |
| `intext:` | Word in page body | `intext:"password"` |
| `filetype:` / `ext:` | File extension | `filetype:sql` |
| `OR` / `\|` | Either term | `ext:bak OR ext:old` |
| `-` | Exclude | `-www` |
| `" "` | Exact phrase | `"index of /"` |
| `*` | Wildcard | `"api_key=*"` |

**Subdomain sweep (do this first):**
```
site:example.com -www
site:*.example.com -site:www.example.com
```

---

## 1. Universal Checks (any stack)

### Open directory listings
```
site:example.com intitle:"index of"
site:example.com intitle:"index of" "parent directory"
site:example.com intitle:"index of" (backup OR backups OR old OR archive)
```

### Backup, old and temp files
```
site:example.com ext:bak OR ext:old OR ext:backup OR ext:orig OR ext:save OR ext:swp OR ext:tmp
site:example.com ext:zip OR ext:tar OR ext:gz OR ext:7z OR ext:rar
site:example.com inurl:backup OR inurl:dump OR inurl:db
```

### Database dumps
```
site:example.com ext:sql OR ext:sqlite OR ext:db OR ext:mdb
site:example.com ext:sql "INSERT INTO" OR "CREATE TABLE"
```

### Config and secret files
```
site:example.com ext:env OR inurl:.env
site:example.com ext:ini OR ext:conf OR ext:cfg OR ext:config
site:example.com inurl:web.config OR inurl:.htaccess OR inurl:.htpasswd
site:example.com ext:pem OR ext:key OR ext:ppk OR ext:p12 OR ext:pfx
site:example.com inurl:id_rsa OR inurl:.ssh OR inurl:authorized_keys
```

### Version control leftovers
```
site:example.com inurl:.git OR inurl:.svn OR inurl:.hg
site:example.com intitle:"index of" ".git"
site:example.com inurl:.gitignore OR inurl:.gitlab-ci.yml OR inurl:.travis.yml
```

### Logs and error pages
```
site:example.com ext:log
site:example.com intitle:"index of" "error_log" OR "access.log" OR "debug.log"
site:example.com intext:"Fatal error" OR intext:"Stack trace" OR intext:"Traceback (most recent call last)"
site:example.com intext:"SQL syntax" OR intext:"mysql_fetch" OR intext:"ORA-"
```

### Server info pages
```
site:example.com intitle:"phpinfo()" intext:"PHP Version"
site:example.com inurl:phpinfo.php OR inurl:info.php OR inurl:test.php
site:example.com inurl:server-status OR inurl:server-info
```

### Login, admin and panels
```
site:example.com inurl:admin OR inurl:administrator OR inurl:login OR inurl:signin
site:example.com intitle:"admin" intitle:"login"
site:example.com inurl:phpmyadmin OR inurl:adminer OR inurl:pma
```

### Staging, dev and test environments
```
site:example.com inurl:staging OR inurl:stage OR inurl:dev OR inurl:test OR inurl:uat OR inurl:qa
site:example.com intitle:"staging" OR intitle:"development" OR intitle:"test site"
site:dev.example.com OR site:staging.example.com OR site:test.example.com
```

### Documents that may be internal
```
site:example.com ext:pdf OR ext:doc OR ext:docx OR ext:xls OR ext:xlsx OR ext:ppt OR ext:pptx "confidential" OR "internal use only"
site:example.com ext:xls OR ext:xlsx OR ext:csv (password OR username OR email OR ssn)
```

---

## 2. Upload Folders and Image Exposure

Upload paths often hold more than public images: invoices, ID scans, resumes, exports and, in worse cases, uploaded scripts.

### Find upload directories
```
site:example.com inurl:upload OR inurl:uploads OR inurl:files OR inurl:media OR inurl:attachments
site:example.com intitle:"index of" "uploads"
site:example.com intitle:"index of" (images OR img OR media OR files OR assets)
```

### Non-image files sitting in upload paths
```
site:example.com inurl:uploads ext:pdf OR ext:doc OR ext:docx OR ext:xls OR ext:xlsx OR ext:csv
site:example.com inurl:uploads ext:zip OR ext:sql OR ext:bak OR ext:txt
site:example.com inurl:uploads (intext:"invoice" OR intext:"passport" OR intext:"id card" OR intext:"resume")
```

### Executable or script files in upload paths (serious red flag)
```
site:example.com inurl:uploads ext:php OR ext:phtml OR ext:php5 OR ext:jsp OR ext:aspx OR ext:asp
site:example.com inurl:uploads inurl:shell OR inurl:cmd OR inurl:c99 OR inurl:r57
```
A hit here can mean a missing upload filter or a planted web shell. Treat it as an incident.

### Image files
```
site:example.com inurl:uploads (ext:jpg OR ext:jpeg OR ext:png OR ext:gif OR ext:webp)
site:example.com inurl:uploads ext:svg
```
Review for: private photos, scanned documents, screenshots with internal URLs, and images with **EXIF GPS** data. Strip EXIF on upload.

### Upload form pages
```
site:example.com inurl:upload.php OR inurl:upload.aspx OR inurl:fileupload OR inurl:file-upload
site:example.com intext:"choose file" OR intext:"drag and drop" OR intext:"upload your"
```
Check that each upload form requires auth, limits type and size, and renames files.

### Fixes
- Store uploads outside the web root, or on object storage with private ACLs and signed URLs.
- Disable script execution in upload folders (see section 3 and 4 for stack-specific rules).
- Validate by content (magic bytes), not just extension. Rename files, strip EXIF, cap size.
- Disable directory listing (`Options -Indexes` on Apache, `autoindex off;` on Nginx).

---

## 3. WordPress

### Core, plugin and theme exposure
```
site:example.com inurl:wp-content/plugins
site:example.com inurl:wp-content/themes
site:example.com inurl:wp-content/uploads
site:example.com intitle:"index of" "wp-content"
site:example.com intitle:"index of" "wp-content/uploads"
site:example.com inurl:wp-includes intitle:"index of"
```

### Sensitive files
```
site:example.com inurl:wp-config.php OR inurl:wp-config.bak OR inurl:wp-config.old OR inurl:wp-config.txt
site:example.com inurl:wp-content/debug.log
site:example.com inurl:readme.html OR inurl:license.txt
site:example.com inurl:xmlrpc.php
site:example.com inurl:wp-json/wp/v2/users
site:example.com inurl:"?author=1"
```

### Backups from backup plugins
```
site:example.com inurl:wp-content/backup OR inurl:wp-content/backups OR inurl:wp-content/updraft
site:example.com inurl:wp-content/ai1wm-backups OR inurl:wp-content/backup-db
site:example.com inurl:wp-snapshots OR inurl:wp-content/uploads/backup
site:example.com inurl:wp-content ext:zip OR ext:sql OR ext:wpress
```

### Login and admin
```
site:example.com inurl:wp-login.php OR inurl:wp-admin
site:example.com inurl:wp-content/uploads/wc-logs OR inurl:woocommerce-logs
site:example.com inurl:wp-content/uploads/sucuri OR inurl:wp-content/uploads/wpforms
```

### PHP files in uploads (should never be reachable)
```
site:example.com inurl:wp-content/uploads ext:php
```

### Fixes
- Move or block `wp-config.php`, delete backup copies from the web root.
- Set `WP_DEBUG_LOG` to a path outside the web root, or turn it off in production.
- Block PHP execution in `wp-content/uploads` (Nginx: `location ~* /uploads/.*\.php$ { deny all; }`).
- Disable or restrict `xmlrpc.php`; restrict user enumeration via REST and `?author=`.
- Keep core, plugins and themes updated; remove unused plugins.

---

## 4. Laravel / PHP

```
site:example.com inurl:.env
site:example.com intitle:"index of" ".env"
site:example.com intext:"APP_KEY=" OR intext:"DB_PASSWORD="
site:example.com inurl:storage/logs OR inurl:laravel.log
site:example.com intitle:"index of" "storage"
site:example.com inurl:storage/app/public
site:example.com inurl:/telescope OR inurl:/horizon OR inurl:/_ignition OR inurl:/_debugbar
site:example.com intext:"Whoops, looks like something went wrong"
site:example.com intext:"Illuminate\\" intext:"Stack trace"
site:example.com inurl:vendor intitle:"index of"
site:example.com inurl:composer.json OR inurl:composer.lock OR inurl:package.json
site:example.com inurl:artisan OR inurl:phpunit.xml OR inurl:.phpunit.result.cache
```

### Fixes
- Web root must be `public/` only. Never expose the project root.
- `APP_DEBUG=false` and `APP_ENV=production`.
- Protect `/telescope`, `/horizon` with auth gates, or disable in production.
- Rotate `APP_KEY` and DB credentials if `.env` was ever exposed.
- Block dotfiles in the server config (`location ~ /\. { deny all; }`).

---

## 5. Node.js / Next.js / Frontend

```
site:example.com ext:map
site:example.com inurl:_next/static ext:map
site:example.com inurl:.env OR inurl:.env.local OR inurl:.env.production OR inurl:.env.development
site:example.com inurl:package.json OR inurl:package-lock.json OR inurl:yarn.lock OR inurl:pnpm-lock.yaml
site:example.com inurl:node_modules
site:example.com inurl:/_next/data
site:example.com inurl:/api/ (inurl:debug OR inurl:test OR inurl:internal OR inurl:admin)
site:example.com inurl:/__nextjs OR inurl:/_next/webpack-hmr
site:example.com intext:"ReferenceError" OR intext:"TypeError" intext:"at Object."
site:example.com intext:"Cannot GET" OR intext:"Express" intext:"stack"
site:example.com inurl:firebaseio.com OR inurl:firebaseapp.com
site:example.com ext:js (intext:"apiKey" OR intext:"secret" OR intext:"token" OR intext:"Bearer ")
```

### Fixes
- Don't ship source maps to production (or upload them privately to your error tracker only).
- Only `NEXT_PUBLIC_*` variables reach the browser. Never put secrets there.
- Remove dev routes and debug endpoints from production builds.
- Set `NODE_ENV=production` so stack traces aren't returned to users.
- Audit built JS for keys: anything in the browser is public.

---

## 6. API and Developer Tooling

```
site:example.com inurl:swagger OR inurl:swagger-ui OR inurl:openapi.json OR inurl:swagger.json
site:example.com inurl:api-docs OR inurl:redoc OR inurl:apidocs
site:example.com inurl:graphql OR inurl:graphiql OR inurl:playground OR inurl:altair
site:example.com inurl:/v1/ OR inurl:/v2/ OR inurl:/api/v1 intext:"error"
site:example.com inurl:actuator OR inurl:actuator/env OR inurl:actuator/heapdump OR inurl:actuator/health
site:example.com inurl:/metrics OR inurl:/prometheus
site:example.com inurl:/.well-known/ intitle:"index of"
site:example.com intext:"Postman" ext:json inurl:collection
```

### Fixes
- Put API docs behind auth in production, or serve only a public subset.
- Disable GraphQL introspection and playgrounds in production.
- Restrict actuator to `health` only and put it behind auth or an internal network.
- Don't expose `/metrics` publicly.

---

## 7. AWS and Cloud Storage

### Public buckets named after your org
```
site:s3.amazonaws.com "example"
site:s3.amazonaws.com inurl:example
site:*.s3.amazonaws.com "example"
site:blob.core.windows.net "example"
site:storage.googleapis.com "example"
site:digitaloceanspaces.com "example"
site:*.r2.dev "example"
```

### On your own domain
```
site:example.com inurl:s3.amazonaws.com
site:example.com intext:"s3.amazonaws.com" OR intext:"blob.core.windows.net" OR intext:"storage.googleapis.com"
site:example.com intext:"AKIA" OR intext:"ASIA"
site:example.com ext:json (intext:"aws_access_key_id" OR intext:"AccessKeyId")
site:example.com inurl:.aws OR inurl:credentials OR inurl:aws-exports.js
site:example.com intext:"ListBucketResult"
site:example.com intext:"NoSuchBucket" OR intext:"NoSuchKey"
```
`NoSuchBucket` on a subdomain can indicate a **dangling DNS record** that someone else could claim (subdomain takeover). Fix the DNS record.

### Fixes
- Enable S3 **Block Public Access** at the account level.
- Use CloudFront with Origin Access Control instead of public buckets.
- Rotate any key matching `AKIA...` that appeared publicly, then review CloudTrail.
- Remove DNS records pointing to deleted buckets, apps or services.
- Run scanners on your own account: Prowler, ScoutSuite, AWS Access Analyzer.

---

## 8. DevOps, CI/CD and Infrastructure

```
site:example.com ext:yml OR ext:yaml (inurl:docker-compose OR inurl:.gitlab-ci OR inurl:k8s OR inurl:deployment)
site:example.com inurl:Dockerfile OR inurl:docker-compose.yml
site:example.com ext:tfstate OR ext:tfvars OR inurl:terraform.tfstate
site:example.com inurl:.circleci OR inurl:.github/workflows OR inurl:Jenkinsfile
site:example.com inurl:kubeconfig OR inurl:.kube/config
site:example.com intitle:"Jenkins" OR intitle:"Grafana" OR intitle:"Kibana" OR intitle:"Prometheus" OR intitle:"Portainer"
site:example.com intitle:"SonarQube" OR intitle:"Nexus Repository" OR intitle:"Argo CD" OR intitle:"Rancher"
site:example.com inurl:/jenkins OR inurl:/grafana OR inurl:/kibana OR inurl:/_cat/indices
site:example.com inurl:5601 OR inurl:9200 OR inurl:8080 OR inurl:8888
site:example.com ext:ipynb OR inurl:jupyter
```

### Fixes
- Dashboards go behind SSO, VPN or IP allow-lists. Never public by default.
- Never commit Terraform state; use a remote encrypted backend.
- Keep CI configs free of inline secrets; use the platform's secret store.

---

## 9. Databases and Data Stores

```
site:example.com intitle:"phpMyAdmin" OR intitle:"Adminer" OR intitle:"pgAdmin"
site:example.com intitle:"mongo-express" OR intitle:"Redis Commander" OR intitle:"RedisInsight"
site:example.com intitle:"Elasticsearch" intext:"cluster_name"
site:example.com ext:sql OR ext:dump OR ext:sqlite OR ext:db
site:example.com ext:json (intext:"mongodb://" OR intext:"postgres://" OR intext:"mysql://" OR intext:"redis://")
site:example.com ext:env OR ext:ini intext:"DB_HOST" OR intext:"DATABASE_URL"
```

### Fixes
- Databases should never be internet-reachable. Bind to private network only.
- Rotate any credentials that appeared in public files.

---

## 10. Leaked Secrets and Tokens (on your domain)

```
site:example.com intext:"api_key" OR intext:"apikey" OR intext:"api-key"
site:example.com intext:"secret_key" OR intext:"client_secret" OR intext:"private_key"
site:example.com intext:"-----BEGIN RSA PRIVATE KEY-----" OR intext:"-----BEGIN OPENSSH PRIVATE KEY-----"
site:example.com intext:"Authorization: Bearer"
site:example.com intext:"xoxb-" OR intext:"xoxp-"
site:example.com intext:"sk_live_" OR intext:"pk_live_"
site:example.com intext:"ghp_" OR intext:"glpat-"
site:example.com intext:"AIza"
```

| Prefix | Usually means |
|---|---|
| `AKIA` / `ASIA` | AWS access key |
| `AIza` | Google API key |
| `sk_live_` | Stripe secret key |
| `xoxb-` / `xoxp-` | Slack token |
| `ghp_` | GitHub personal access token |
| `glpat-` | GitLab personal access token |

If any is real: **revoke and rotate first**, investigate second.

---

## 11. CMS and Other Platforms (quick hits)

### Drupal / Joomla
```
site:example.com inurl:CHANGELOG.txt OR inurl:INSTALL.txt OR inurl:UPGRADE.txt
site:example.com inurl:sites/default/files OR inurl:sites/default/settings.php
site:example.com inurl:administrator/manifests OR inurl:configuration.php-dist
```

### Magento
```
site:example.com inurl:app/etc/local.xml OR inurl:app/etc/env.php
site:example.com inurl:var/log OR inurl:var/backups OR inurl:downloader
```

### Django / Flask / Rails
```
site:example.com intext:"DEBUG = True" OR intext:"Django Version"
site:example.com intitle:"Werkzeug Debugger" OR inurl:/console
site:example.com inurl:config/database.yml OR inurl:config/secrets.yml OR inurl:config/master.key
site:example.com intitle:"Action Controller: Exception caught"
```

### ASP.NET / IIS
```
site:example.com inurl:web.config OR inurl:appsettings.json OR inurl:appsettings.Development.json
site:example.com inurl:trace.axd OR inurl:elmah.axd
site:example.com intext:"Server Error in '/' Application"
```

### Fixes
- Turn off debug modes in production (Django `DEBUG=False`, Flask debugger off, Rails `production` env).
- Block `elmah.axd`, `trace.axd` and installers from public access.

---

## 12. Email, People and Internal Info Leakage

```
site:example.com ext:xls OR ext:csv "email" "phone"
site:example.com intext:"@example.com" ext:xls OR ext:xlsx OR ext:csv
site:example.com filetype:pdf "internal" OR "draft" OR "not for distribution"
site:example.com intext:"employee" ext:xls OR ext:xlsx
site:example.com inurl:intranet OR inurl:internal OR inurl:private OR inurl:confidential
```

---

## 13. Noise Reducers

```
-site:github.com -site:stackoverflow.com -site:gitlab.com -site:pastebin.com
-inurl:blog -inurl:tutorial -inurl:docs
```
Combine freely, but keep `site:example.com` on every query.

**Tips**
- Google limits very long queries (about 32 words). Split big `OR` chains.
- Too many rapid queries may trigger CAPTCHAs. Space them out.
- Also try Bing and DuckDuckGo; their indexes differ.
- Use `cache:` is no longer supported by Google; use Wayback Machine (`web.archive.org`) for historical copies of leaked pages.

---

## 14. Beyond Google (better for secrets and exposed services)

| Tool | Use |
|---|---|
| **gitleaks**, **trufflehog** | Scan Git repos and history for secrets |
| **GitHub secret scanning** | Built-in alerts for pushed secrets |
| **Shodan**, **Censys**, **FOFA** | Exposed ports, databases, dashboards |
| **crt.sh** | Certificate transparency: list all subdomains |
| **subfinder**, **amass** | Subdomain enumeration |
| **httpx**, **nuclei** | Probe live hosts and run exposure templates |
| **Wayback Machine** | See files that existed historically |
| **GHDB (Exploit-DB)** | Maintained list of community dorks |
| **Prowler**, **ScoutSuite** | Cloud configuration audits |

GitHub code search for your org:
```
org:yourorg password OR secret OR api_key
org:yourorg filename:.env
org:yourorg filename:id_rsa
```

---

## 15. Audit Workflow

1. **Scope:** list domains, subdomains and cloud accounts you're authorized to test.
2. **Enumerate:** crt.sh, subfinder, `site:*.example.com -www`.
3. **Run dorks** by section (1 universal, then your stack's section).
4. **Triage:** is the hit real, reachable and sensitive? Note URL and date. Avoid downloading data you don't need; a screenshot of the listing is usually enough.
5. **Fix:** remove or block the file, disable listings, rotate any exposed secret.
6. **Request removal:** Google Search Console, *Removals* tool, for cached URLs. Make sure the file is truly gone first.
7. **Retest** after fixes and again on a schedule (monthly or after big deployments).

### Findings tracker template

| # | Date | Dork used | URL | Type | Severity | Fix | Status |
|---|------|-----------|-----|------|----------|-----|--------|
| 1 |  |  |  |  | High / Med / Low |  | Open / Fixed |

---

## 16. Quick Server Hardening Snippets

**Apache**
```apache
Options -Indexes
<FilesMatch "^\.">
    Require all denied
</FilesMatch>
<FilesMatch "\.(env|log|sql|bak|old|ini|conf)$">
    Require all denied
</FilesMatch>
<Directory "/var/www/html/wp-content/uploads">
    <FilesMatch "\.php$">
        Require all denied
    </FilesMatch>
</Directory>
```

**Nginx**
```nginx
autoindex off;
location ~ /\.            { deny all; }
location ~* \.(env|log|sql|bak|old|ini|conf)$ { deny all; }
location ~* /uploads/.*\.php$ { deny all; }
```

**IIS (web.config)**
```xml
<system.webServer>
  <directoryBrowse enabled="false" />
  <security>
    <requestFiltering>
      <fileExtensions>
        <add fileExtension=".env" allowed="false" />
        <add fileExtension=".log" allowed="false" />
        <add fileExtension=".bak" allowed="false" />
      </fileExtensions>
    </requestFiltering>
  </security>
</system.webServer>
```

**Add a `security.txt`** at `/.well-known/security.txt` so researchers know where to report:
```
Contact: mailto:security@example.com
Expires: 2027-12-31T23:59:59Z
Policy: https://example.com/security-policy
```

---

## 17. Reminders

- A clean dork result does **not** prove you're secure. Google only shows what it has crawled.
- Treat any exposed secret as compromised: rotate first, investigate after.
- Keep written authorization for any test on assets you don't personally own.
- Report third-party exposures responsibly; don't access, keep or share the data.

*Last updated: December 2026. Dorks change as Google adjusts its index, so verify and adapt.*
