# UniFi Spamhaus DROP Feeds

Automatically updated, plain-text CIDR blocklists converted from the free **Spamhaus DROP (Don't Route Or Peer)** IPv4 and IPv6 feeds for **UniFi Gateway Dynamic Network Lists** (Zone-Based Firewall).

* **IPv4 Feed:** `https://raw.githubusercontent.com/<you>/unifi-spamhaus-feeds/main/drop-v4.txt`
* **IPv6 Feed:** `https://raw.githubusercontent.com/<you>/unifi-spamhaus-feeds/main/drop-v6.txt`

## Attribution

* **Data source:** The Spamhaus Project — [Spamhaus DROP Lists](https://www.spamhaus.org/blocklists/do-not-route-or-peer/)
* **FAQs & terms:** Provided free of charge under the [Spamhaus DROP Fair Use Policy](https://www.spamhaus.org/blocklists/drop-fair-use-policy/) (no warranty implied). See the [Spamhaus DROP FAQs](https://www.spamhaus.org/faqs/do-not-route-or-peer-drop/) for details.
* **Updates:** Synced automatically once daily via GitHub Actions.

## UniFi Setup

### 1. Add Dynamic Network Lists

1. Go to **Networks → Network Lists → Create New**.
2. Create **Spamhaus DROP v4** (**Type:** IPv4, **Source:** Dynamic, paste the IPv4 raw URL above, **Refresh:** 24 hours).
3. Create **Spamhaus DROP v6** (**Type:** IPv6, **Source:** Dynamic, paste the IPv6 raw URL above, **Refresh:** 24 hours).
4. Trigger a refresh and confirm both lists load with non-zero entries.

### 2. Create 4 Separate Firewall Policies

Go to **Settings → Policy Table** and create **4 separate Block policies**—2 for IPv4 and 2 for IPv6 (keep them ordered above broad allow rules, and **match the IP Version to the list**):

1. **External → Gateway (IPv4):** Source Zone `External` (IP → List → `Spamhaus DROP v4`), Action `Block`, Destination Zone `Gateway`, IP Version `IPv4`, enable **Flows Logging**.
2. **External → Internal (IPv4):** Source Zone `External` (IP → List → `Spamhaus DROP v4`), Action `Block`, Destination Zone `Internal`, IP Version `IPv4`, enable **Flows Logging**.
3. **External → Gateway (IPv6):** Source Zone `External` (IP → List → `Spamhaus DROP v6`), Action `Block`, Destination Zone `Gateway`, IP Version `IPv6`, enable **Flows Logging**.
4. **External → Internal (IPv6):** Source Zone `External` (IP → List → `Spamhaus DROP v6`), Action `Block`, Destination Zone `Internal`, IP Version `IPv6`, enable **Flows Logging**.

### 3. Check Logs

Go to **Insights → Flows** and filter by **Blocked** or your policy name to see dropped traffic.
