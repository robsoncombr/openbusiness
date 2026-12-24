# Access and security

The collection is private because its value depends on it. Security here has two purposes: to let the right people in without friction, and to know what happened when something goes wrong.

## The infrastructure

The repositories run on Git infrastructure that the company hosts and controls. They are not kept or distributed on GitHub or comparable public repository providers.

## Rules of access

| Allowed | Not allowed |
| --- | --- |
| Individual, authenticated access for each authorized person | Sharing credentials with people outside the organization |
| Any number of authorized people in the member organization | Making the access public |
| Using the code in the member's own products | Redistributing repository content publicly |

## How access is made accountable

- **Signed access:** signed credentials, or an equivalent authenticated mechanism, tie each access to a subscriber.
- **Identified versions:** every version can be told apart from the others.
- **Checksums:** each version has its own, so anyone can confirm that a copy matches what was published.
- **Records:** access and distribution events are logged.
- **Traceability:** authorized distribution can be followed, which helps identify where an unauthorized leak began.

Together, these measures discourage redistribution. No single one is proof. A checksum confirms which version a file is. It does not say who leaked it, and identifying a person requires additional controls designed for that purpose.

## Privacy

Access records concern real people. They are kept for security and accountability, with safeguards that match. Brazilian counsel finalizes what is recorded, how long it is kept and how an investigation is carried out.

## When a leak is suspected

1. Preserve the records and the evidence.
2. Confirm that the material is from the collection, and which version it is.
3. Limit the damage: review the access involved and close what is compromised.
4. Investigate within the procedure that counsel has approved.
5. Speak to the member concerned before drawing conclusions.
6. Decide on the action, under the contract.
7. Record what happened and improve the control that failed.

## Keeping the service available

- Backups of the repositories and of the membership records
- Restoration tested, so that a backup is known to work
- An incident response procedure with a responsible person
- A notice to members when an incident affects them

## Points still open

| Point | Definition |
| --- | --- |
| Git platform and hosting | To be decided by Robson |
| Signing and authentication method | To be decided by Robson |
| Backup schedule and location | To be decided by Robson |
| Person responsible for incidents | To be decided by Robson |

---

Previous: [Technical support](13-support.md) | Next: [Separate services](15-separate-services.md) | [Back to README](../README.md)
