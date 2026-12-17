# Domain guide

How the main ideas fit together, in plain language. The exact definitions are in [GLOSSARY.md](https://github.com/byzandome/tower/blob/main/GLOSSARY.md). This describes the designed behaviour.

## Who is who

- An **Organization** is a real-estate company. It operates one or more **Buildings**.
- A **Client Account** is the company or residential unit that uses services in a building. Its **Account Owner** invites **Members**.
- **Staff** work for an organization and operate services in the buildings they are assigned to.
- Everyone is a **Person** with one login. What they can do depends on their **Role**.

A **Building** is called a building everywhere. It is never called a "tower", because Tower is the name of the platform.

## Two kinds of service

A **Service** is something a building offers. It can be reservable, requestable, or both.

- **Reservable**: used during a time slot on a **Resource**, such as a meeting room, a rest room or a treatment chair. A resource has a capacity. An exclusive resource cannot be booked twice for overlapping times.
- **Requestable**: asked for, then fulfilled by staff. Stationery, food and valet parking work this way. A request can include **Catalog Items** with stock, and moves through states such as requested, accepted and delivered. Each **Fulfillment Team** (kitchen, bar, valet) sees its own live queue.

Administrators add services and custom fields without code. A service with special rules, such as valet with a licence plate, is a module in the codebase that plugs into the same contract.

## Credits

**Credits** are Tower's unit of consumption. They are not money.

1. A **Client Account** has a **Wallet**. Its balance is the sum of immutable **Ledger Entries**, never a number that gets edited.
2. The account owner gives each **Member** an **Allocation**, the part of the wallet they may spend in a period.
3. Reserving or requesting spends credits. They are held while a reservation is pending and consumed when it starts.
4. Cancelling returns credits according to the service's **Cancellation Policy**, for example a percentage depending on how early it is cancelled.
5. A member who needs more files a **Credit Request**, and the account owner approves or declines it.
6. The wallet recharges on a schedule the organization sets.

In the first release administrators assign credits and billing happens outside Tower. Online payments come later.

## A reservation, end to end

1. A member picks a building, a service and a time slot. Tower checks the building's hours and closed days, the booking window, the duration limits and the member's allocation.
2. The reservation is created. The database guarantees it cannot overlap another on the same exclusive resource.
3. Credits are held in the ledger. The member gets an **Access Pass**, a short-lived signed QR code.
4. Reminders are sent before it starts and before it ends.
5. At the building, reception staff validate the pass in the admin web. The action is recorded.
6. When the slot starts, held credits are consumed. If the member cancels before, the policy decides what comes back.

## Vouchers, news and doors

- A **Voucher** is a grant from an administrator that covers credits or a specific service, with an expiry. Vouchers arrive in phase 2.
- A **News Post** is an announcement from an organization to the members of its buildings.
- A **Door Integration** lets an external system, such as a turnstile, check passes with a key limited to one building. Also phase 2.

## Privacy

Every person accepts a versioned **Privacy Notice**, and that **Consent** is recorded. A **Data Subject Request** can export or erase a person's data; erasure anonymises the person and keeps the ledger consistent. Sensitive actions leave an **Audit Record**.
