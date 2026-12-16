# Property Toolbelt

Command-line tools for the places you live in, rent out or own: homeowner association portals, a rental owner's portal, home insurance and county property records.

Every tool here only reads: none of them pays, files a request or changes a setting.

| Tool | Service | What it reads |
|---|---|---|
| [`cpmfl`](https://github.com/property-toolbelt/campbell-property-management-hoa-cli) | Campbell Property Management homeowner portal | An association account: balance, ledger, payments, documents and requests. |
| [`wabhoa`](https://github.com/property-toolbelt/westernalliancebank-hoa-cli) | Western Alliance Bank association payment portal | Assessment balances, payment history, recurring schedules, saved payment methods and notices. |
| [`rpmfl`](https://github.com/property-toolbelt/rpm-fl-cli) | Real Property Management owner portal (AppFolio) | Rental properties and leases, the owner ledger, rent charges, unpaid bills, 1099s and management agreements. |
| [`kin`](https://github.com/property-toolbelt/kin-cli) | Kin Insurance | Policies, coverage limits and deductibles, policy documents and payments. |
| [`pbca`](https://github.com/property-toolbelt/palm-beach-county-appraiser-fl-cli) | Palm Beach County, Florida property records | Owner, parcel number, values, exemptions, sale history and building details. Public records: no account needed. |

## Getting started

Each repository's README has its install steps, its sign-in and every command. Most of the tools are written in Rust and install from source, for example:

```sh
cargo install --git https://github.com/property-toolbelt/kin-cli --locked
kin --help
```

On macOS, `make install` from a checkout, where a repository has it, also signs the program, so the keychain's permission for it survives an update.

- **Sign-in:** you sign in as yourself, to your own account. Passwords, keys and sessions are kept in your operating system's keychain, or in a file encrypted under a key held there.
- **Several logins:** a tool that keeps more than one login takes `--profile <name>` to say which.
- **Scripts and agents:** `--json` prints machine-readable output.

## Unofficial

Everything here is unofficial: none of it is affiliated with or endorsed by a company or agency it names. Many of these services publish no API for their customers, so a change on their side can break a tool without notice. Use a tool only with your own account, and check that the service's terms allow it.

## License

Each repository is licensed under the GNU Affero General Public License, version 3 only (AGPL-3.0-only); see its LICENSE.
