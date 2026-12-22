# One Nation Pakistan — Login Accounts (production, live)

Sign in at **https://1nationpakistan.org/login** (the "Sign In" button in the website header).

| Role | Email | Password | Can do |
|---|---|---|---|
| **Admin** | `admin@onenationpakistan.org` | `1NP-Admin!2026#Ghazi$Khan` | Full CMS: journal, events, page texts, site settings, team, media, messages, applications, accounts |
| **Admin (legacy)** | `admin@1np.com` | `1NP-Admin!2026#Ghazi$Khan` | Same as above |
| **HR** | `hr@1nationpakistan.org` | `1Nation-HR!2026#Pk` | HR Workspace: events, applications, messages, overview |
| **HR (legacy)** | `hr@1np.com` | `1NP-HR!2026@Abbottabad#77` | Same as above |
| **Member** | `member@onenationpakistan.org` | `1NP-Member!2026#Pk` | Team member sign-in |
| **Member (Events Coordinator)** | `coordinator@onenationpakistan.org` | `1NP-Coord!2026#Pk` | Team member sign-in |

- After login: admins land on `/admin` (Content Manager), HR lands on `/hr` (HR Workspace).
- New accounts for HR or members: **Admin → Accounts → Create account** (role: admin / hr / member).
- Password reset per account: **Admin → Accounts → key icon**.
- Change any password anytime from the Accounts screen.

> Roles: **admin** = full CMS. **hr** = events + applications + messages + overview. **member** = read-mostly.
>
> These accounts were re-verified live on 1 Dec 2026 (login + role-guarded APIs tested OK).
