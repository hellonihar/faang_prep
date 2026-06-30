# Phone Book / Contact Manager

## Requirements

- Add, edit, delete contacts
- Each contact: name, phone numbers (mobile, home, work), email, address, company, notes
- Search contacts by name, phone number, email
- Support multiple phone numbers per contact
- Group contacts (e.g., Family, Friends, Work)
- Favorites / blocked list
- Merge duplicate contacts
- Export/import contacts (vCard format)
- Recently contacted list

## Core Classes

```
PhoneBook
 ├── contacts: Map<String, Contact>
 ├── groups: Map<String, Group>
 ├── searchEngine: SearchEngine
 └── recentContacts: LRUCache<String>

Contact
 ├── id: String
 ├── firstName: String
 ├── lastName: String
 ├── displayName: String
 ├── phoneNumbers: List<PhoneNumber>
 ├── emailAddresses: List<EmailAddress>
 ├── address: Address (nullable)
 ├── company: String (nullable)
 ├── notes: String (nullable)
 ├── isFavorite: boolean
 ├── isBlocked: boolean
 ├── groups: List<String>
 ├── lastContacted: DateTime (nullable)
 └── createdAt: DateTime

PhoneNumber
 ├── label: String (mobile, home, work)
 ├── number: String
 └── isPrimary: boolean

EmailAddress
 ├── label: String (personal, work)
 └── email: String

Group
 ├── id: String
 ├── name: String
 ├── contacts: List<String>
 └── description: String

SearchEngine
 ├── index: Map<String, List<String>>  (normalized term → contactIds)
 ├── buildIndex(contacts)
 ├── search(query): List<Contact>
 └── autocomplete(prefix): List<String>
     └── Uses Trie for name prefix matching

ContactMerger
 └── merge(c1, Contact c2): Contact
     └── Smart merge: prefers non-null fields, combines phone numbers

BlockedList
 ├── blockedIds: Set<String>
 └── isBlocked(contactId): boolean
```

## Key Design Decisions

- Search engine builds an inverted index from normalized terms (name parts, phone digits, email local parts)
- Trie for autocomplete on contact names (prefix matching)
- LRU cache for recent contacts (size-limited, most recently contacted retained)
- Each contact supports multiple phone numbers and emails with labels
- Merge strategy: field-level fusion, preferring non-null values and combining phone/email lists
- Search matches partial phone number (e.g., "9876" matches "99876")
- Blocked contacts not shown in search results but still stored in contacts list

## Edge Cases

- Duplicate contact on import → prompt to merge or skip
- Contact with no phone number → still valid (email-only contact)
- Search query empty → return all contacts (paginated)
- Phone number normalization → "123-456-7890", "(123) 456-7890", "1234567890" all match
- Contact in group deleted → remove from group automatically
- Favorites limit (optional) → VIP tier or unlimited
- Export with custom fields → vCard extension properties
