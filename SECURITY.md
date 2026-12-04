# Security and local configuration

## Secret management

Do not commit JWT signing keys, database passwords, access tokens or environment-specific secrets. Use ASP.NET Core User Secrets for development and environment variables or a managed secret store for deployed environments. The committed development configuration contains only non-secret defaults.

From the directory containing the API project, generate a unique development key in PowerShell 7:

```powershell
$key = [Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
dotnet user-secrets set 'Authentication:SecretForKey' $key
Remove-Variable key
dotnet user-secrets set 'ConnectionStrings:DefaultConnection' '<your local database connection string>'
```

Outside development, provide `Authentication__SecretForKey`, `Authentication__Issuer`, `Authentication__Audience` and `ConnectionStrings__DefaultConnection` securely. Never share secret values in issues, logs, PRs or screenshots. Use distinct keys per environment.

## Credential rotation checklist

- If a credential is suspected of exposure, treat it as compromised and rotate or revoke it in each affected environment.
- Redeploy with a fresh signing key; previously signed access tokens must no longer validate.
- For affected sessions, revoke active refresh-token families as appropriate, and require users to authenticate again.
- Confirm that old credentials fail and new credentials work. Coordinate with affected clients before rotation.
- Check repository history, other branches, build logs and backups for sensitive data. Removing a value in a later commit does not erase earlier versions.
- Enable available repository secret scanning and push protection. Any history rewrite requires separate coordination with contributors and is not a substitute for rotation.

## Reporting

Report suspected security problems privately to the maintainer. Do not include live credentials or sensitive user data in public issues.
