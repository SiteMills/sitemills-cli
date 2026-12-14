# Site actions: letting AI assistants use a live site (`site-actions.json`)

People can use a SiteMills site from their own AI assistant (ChatGPT, Claude, Gemini and others) when the site's owner allows it. The owner chooses what is offered: backend handlers declared as **actions** in `site-actions.json`, at the root of the project's code. Then the owner or a Developer on the project turns the feature on: in the project's Settings, with the developer CLI, or through the SiteMills connector. People add the **SiteMills Sites** connector (`https://sites.sitemills.com/mcp`) to their assistant. Through it, the assistant finds sites with `search_sites`, lists a site's actions with `get_site_actions` and runs one with `call_site_action`.

- Only declared actions can be called this way. Each call runs the action's handler on the **live (PROD) site**, never the Working Draft, DEV or STAGING.
- Calls run **anonymously** (`signIn: "none"`): the handler sees a signed-out caller. An action declared `signIn: "required"` runs **as the person**, signed in, once they have approved the site on SiteMills (see [Signed-in actions](#signed-in-actions)).
- Any project's owner, or a Developer on the project, can turn it on. People's assistants find the site with `search_sites` only while the project is listed publicly in the marketplace, or are given its address (see [How people find the site](#how-people-find-the-site)).

## When the user asks for it

Requests like "let AI assistants use my site", "make my site usable from ChatGPT or Claude" or "let people book through their AI":

1. **Choose the actions with the owner.** Declare only the handlers the owner wants anyone's AI assistant to call. Read each handler first. A `signIn: "none"` action must work for a signed-out caller with nothing but the declared input (see [How calls run](#how-calls-run)). One that needs to know who the person is, such as booking in their name or reading their own orders, is `signIn: "required"`: it gets `ctx.user` and the declared input, and nothing else (see [Signed-in actions](#signed-in-actions)).
2. **Write `site-actions.json` at the project's root** (beside `sitemills.json`), in the format below. For each action, tell the owner what you set `changesData` and `signIn` to, and why.
3. **Never ask for a secret** anywhere in the file: a password, PIN, card number, security or one-time code, API key, token, seed phrase or bank details. SiteMills refuses the file (see [Text that asks for secrets](#text-that-asks-for-secrets-is-refused)). That step stays on the site. For a payment, for example, the handler returns a checkout link for the person to open.
4. **Test each handler as the assistant will call it**, with exactly the input an assistant would send. In a test file, call a `signIn: "none"` handler with `backend.call('<handler>', input)` outside `withUser`, and a `signIn: "required"` one inside `withUser({ id: email, email }, ...)`, where `id` is the email address, as a signed-in call gives it.
5. **Deploy to production.** Assistants only reach the live site, and the actions are read from the code deployed there. A new or changed file counts only once it is deployed to PROD. As for any production deploy, do it when the owner asks, or offer it.
6. **Turn it on when asked, or say how.** The project's owner or a Developer turns it on, and only when they ask: in the project's **Settings → AI assistants** (turn on **Let people use this site through AI assistants**; the daily call limit starts at 100), with `sitemills-cli ai-assistants on <projectId>` (in CLI releases that have it), or through the SiteMills connector (see [Turning it on from a tool](#turning-it-on-from-a-tool)). Before it goes on, show them the actions and tell them what calls cost (see [Cost and limits](#cost-and-limits)). Tell them how people reach the site: they add the SiteMills Sites connector to their own assistant, then find the site with search (only while the project is listed publicly in the marketplace) or give it the site's address. Give the owner the steps in [How people use the site](#how-people-use-the-site) to share.
7. **After any later change to the file, it must be confirmed.** Turning it on approves the file deployed at that moment. A changed file deployed to production turns the actions off until the owner or a Developer reviews it and confirms: **Settings → AI assistants** shows **Changes waiting for review**, and the CLI and the SiteMills connector show the new actions the same way. So after deploying a changed `site-actions.json`, say the actions are off until it is confirmed, and confirm it only when they ask.
8. **Before adding, removing or rewording a signed-in action, tell the owner that everyone who connected the site will be asked to approve it again.** Each person's approval covers the site's `signIn: "required"` actions as they saw them (see [When people are asked again](#when-people-are-asked-again)). Changes to `signIn: "none"` actions or the `summary` don't ask anyone again.

Only the project's owner or a Developer can turn it on, confirm changed actions or change the limit. Readers on the project can see the setting but not change it, and SiteMills staff can't change it for a site they aren't a member of. An account restricted from building can turn it off but not on: turning it on or changing the limit is refused with the restriction's reason (`BUILD_RESTRICTED`). Never say it's live before it has been turned on. If it can't be turned on, the setting says why (`unavailableReason`, and the card in **Settings → AI assistants**): for example, nothing valid is deployed to production yet, or SiteMills has turned AI assistants' use of sites off for now. See also [When SiteMills turns it off for a site](#when-sitemills-turns-it-off-for-a-site).

**The SiteMills agent in the builder has no tool for it.** If you are that agent, tell the owner or a Developer to turn it on in **Settings → AI assistants**, with `sitemills-cli ai-assistants on <projectId>`, or through the SiteMills connector in their own AI assistant.

### Turning it on from a tool

With the SiteMills connector (`https://sitemills.com/mcp`, the one that builds and manages projects, not SiteMills Sites):

1. **Read it** with `get_project_settings`, action `ai_assistants`. It answers the setting (`enabled`, `dailyCallLimit`, `version`), whether the caller may change it (`canManage`), whether it can be turned on (`available`, or `unavailableReason`), `changesWaiting`, and the live declaration: `declaration.state`, `declaration.sha256` and each action as assistants are told it.
2. **Show the person** the actions, the daily limit (100 unless they choose another, 1 to 100,000) and what calls cost, and say that anyone's AI assistant can then run them anonymously.
3. **When they ask, turn it on** with `update_project_settings`, action `set_ai_assistants`: `enabled: true`, the `version` and `declarationSha256` you read, and `dailyCallLimit` if they chose one. Left out, the limit is the saved one while it is on, else 100. Turning it on approves exactly the actions you read. If the live `site-actions.json` changed, or someone else changed the setting since you read it, it is refused (409): read it again and show them what changed.
4. **To turn it off,** send `enabled: false` with the `version` read. That is always allowed, also while SiteMills has it off.
5. **After a changed `site-actions.json` is deployed to production,** read `ai_assistants` again: `changesWaiting` is true and the declaration shows the new actions. Confirming is turning it on again with the new `declaration.sha256`, which keeps the saved limit unless they choose another. Then read it once more to check it's on.

The developer CLI does the same with `sitemills-cli ai-assistants <projectId>` (show), `sitemills-cli ai-assistants on <projectId> [--limit <n>]` and `sitemills-cli ai-assistants off <projectId>`, in releases that list `ai-assistants` in `sitemills-cli help`. Both send the person's own sign-in, so the same rules apply as in Settings.

## The file

`site-actions.json`, at the root of the project's code, beside `sitemills.json`. It isn't under `contracts/`: a contract is named after its handler file, so `contracts/site-actions.json` is the endpoint contract of a handler file named `server/handlers/site-actions.ts`, and is read as one.

```json
{
  "version": 1,
  "summary": "Book a table at Luigi's in Brooklyn.",
  "actions": {
    "list_open_tables": {
      "handler": "listOpenTables",
      "description": "Lists the open tables for one evening.",
      "changesData": false,
      "signIn": "none",
      "input": {
        "date":      { "type": "string", "format": "date", "required": true, "description": "The evening, YYYY-MM-DD" },
        "partySize": { "type": "integer", "minimum": 1, "maximum": 20, "required": true }
      }
    },
    "book_table": {
      "handler": "bookTable",
      "description": "Books a table in your name and emails you the confirmation.",
      "changesData": true,
      "signIn": "required",
      "input": {
        "tableId": { "type": "string", "maxLength": 40, "required": true },
        "note":    { "type": "string", "maxLength": 300 }
      }
    }
  }
}
```

Here `list_open_tables` runs for anyone's assistant, anonymously. `book_table` runs as the person, once they have approved the site (see [Signed-in actions](#signed-in-actions)).

The handler is an ordinary exported handler. The call's input arrives as `params`:

```typescript
// server/handlers/tables.ts
export async function listOpenTables(ctx: any, params: { date: string; partySize: number }) {
  const tables = await ctx.db.collection('tables').find({ seats: { $gte: params.partySize } });
  const bookings = await ctx.db.collection('bookings').find({ date: params.date });
  const booked = new Set(bookings.map((b: any) => b.tableId));
  return {
    date: params.date,
    openTables: tables
      .filter((t: any) => !booked.has(t._id))
      .map((t: any) => ({ tableId: t._id, seats: t.seats })),
  };
}
```

### Rules

SiteMills checks the file when the project is built, and again on every call. Nothing is guessed: an unknown field, a missing one, a value of the wrong type or a value past a limit fails. The message names the first problem and where it is, for example `actions.book_table.input.note.maxLength must be a whole number from 1 to 2000`.

| Where | Rule |
|---|---|
| The file | At most 64 KB. Valid JSON, with no key repeated within one object. A JSON object with exactly `version`, `summary` and `actions`. |
| `version` | The number `1` (not the text `"1"`). |
| `summary` | Required. What the site offers, for the assistant: 1 to 200 characters. |
| `actions` | Required. An object of 1 to 30 actions, by name. |
| Action name | Lowercase letters, digits and `_`, starting with a letter, at most 48 characters (`^[a-z][a-z0-9_]{0,47}$`). It is what the assistant calls. It may not contain a reserved word (see [Names](#names)). |
| Each action | An object with exactly `handler`, `description`, `changesData`, `signIn` and `input`. All five are required. |
| `handler` | The name of a handler the project exports from `server/handlers/`: letters, digits, `_` and `$`, not starting with a digit, at most 128 characters. Names starting with `__` are refused. Two actions may use the same handler. If the backend has no handler by that name, the build reports it and calls to the action fail. |
| `description` | Required. What the action does and what it returns, for the assistant: 1 to 300 characters. |
| `changesData` | Required, `true` or `false`. `true` if the action changes data, sends messages or charges money. |
| `signIn` | Required, `"none"` or `"required"`. `"none"` runs anonymously. `"required"` runs as the person, signed in, after they approve the site (see [Signed-in actions](#signed-in-actions)). |
| `input` | Required. An object of 0 to 20 input fields, by name; `{}` for an action that takes none. |
| Field name | Letters, digits and `_`, starting with a letter, at most 64 characters. It may not contain a reserved word (see [Names](#names)). |
| Text | `summary`, every `description` and every `enum` value must not be blank or contain invisible, control or not-yet-supported characters (see [Characters](#characters)). New lines (`\n`) and tabs are allowed. |

### Input fields

Each field is an object with a `type`, an optional `description` (1 to 300 characters) and an optional `required` (`true` or `false`; a field is optional unless it says `"required": true`). Each type allows only the settings listed for it, and any other key is refused: `maxLength` on an `integer` fails, for example, and so does `minimum` on a `string`.

| `type` | Settings it allows | What a value must be |
|---|---|---|
| `string` | `maxLength`: a whole number from 1 to 2,000 (2,000 when left out). `minLength`: from 0 to the `maxLength`. `enum`: a list of 1 to 50 different strings, each 1 to 200 characters and no longer than the `maxLength`. `format`: `date`, `date-time` or `email`. | Text within the lengths, counted in characters. One of the `enum` values when there is a list. For `date`, a real date written `YYYY-MM-DD`, with a year from 0000 to 9999. For `date-time`, a date and time with its offset, such as `2026-12-24T19:30:00-05:00`, with a year from 0000 to 9999. For `email`, an email address of at most 254 characters, with no white space of any kind (spaces, tabs, no-break or ideographic spaces) and no control or invisible characters. Every string follows [Characters](#characters). |
| `integer` | `minimum`, `maximum`: whole numbers between -2^53 and 2^53, `minimum` no more than `maximum`. | A whole number (`4` or `4.0`, never `"4"` or `4.5`) within the limits. A limit left out is -(2^53 - 1) or 2^53 - 1. A number that looks like a payment card number is refused. |
| `number` | `minimum`, `maximum`: numbers between -2^53 and 2^53, `minimum` no more than `maximum`. | A number within the limits. A limit left out is -(2^53 - 1) or 2^53 - 1. A number that looks like a payment card number is refused. |
| `boolean` | nothing else | `true` or `false`. |

Version 1 has no object or array fields. Keep the input flat: a list of choices is a `string` with an `enum`. The assistant sees the input as a JSON Schema made from these fields, with no other fields allowed.

### Characters

The site's text reaches people's assistants, so it may not hide anything. `summary`, every `description` and every `enum` value are refused if they contain:

- control characters (`U+0000` to `U+001F` and `U+007F` to `U+009F`) other than new lines (`\n`) and tabs, and the line and paragraph separators `U+2028` and `U+2029`;
- invisible characters: every character Unicode marks as default-ignorable, which covers direction controls (`U+202A` to `U+202E`, `U+2066` to `U+2069`, `U+200E`, `U+200F`, `U+061C`), zero-width characters (`U+200B` to `U+200D`, `U+2060`, `U+FEFF`), the soft hyphen, the combining grapheme joiner (`U+034F`), the Hangul fillers (`U+115F`, `U+1160`, `U+3164`, `U+FFA0`), variation selectors (`U+180B` to `U+180F`, `U+FE00` to `U+FE0F`, `U+E0100` to `U+E01EF`) and TAG characters (`U+E0000` to `U+E007F`); characters that look blank (the blank Braille pattern `U+2800`, `U+16FE4` and `U+1D159`); and every other format character;
- private-use characters, noncharacters (such as `U+FFFF`) and broken surrogates;
- characters newer than SiteMills' Unicode version (see below).

One exception: a single text or emoji presentation selector (`U+FE0E` or `U+FE0F`) straight after an emoji or a character that can be one (such as a digit, `#`, `*`, `©` or `®`), as in ❤️, ☺︎ or 1️⃣, is fine. Two in a row, or one at the start, after a letter, a space or new line, an accent or another refused character, is refused.

The message names the character by its code point, such as `summary must not contain invisible or control characters (U+202E, character 12)`. Visible text in any language, accents and emoji are fine.

SiteMills reads characters as Unicode 15.0 has them. A character added to Unicode since then, such as one of the newest emoji, isn't supported yet, and the message says so: `summary must not contain characters that SiteMills' Unicode version (15.0) doesn't have (U+1FAE9, character 2): newer characters, such as the latest emoji, aren't supported yet`. The build and every call check characters the same way.

These rules are for the owner's text. Input values sent by an assistant are the caller's text, so they may hold any character (a zero-width non-joiner in Persian, a joined emoji, the newest emoji); only an `email` value is held to them.

### Names

Action and field names are chosen by the site's owner, like the rest of the file, and assistants see them as written. So that no name passes for SiteMills' or the system's own words, names are read as [secret words](#text-that-asks-for-secrets-is-refused) are (look-alike letters count), in any case:

- `sitemills` is refused anywhere in the name, with or without `_`: `sitemills_refund`, `site_mills_help` and `my_sitemillsbooking` are refused.
- `official`, `verified`, `system` and `admin` are refused as a word of the name. A name's words are split at `_`, digits, where a lowercase letter meets a capital (`adminPanel` is admin and Panel), and before the last capital of a run of capitals followed by a lowercase letter (`ADMINPanel` is ADMIN and Panel): `official_booking`, `isVerified`, `system_notice`, `adminPanel`, `ADMINPanel`, `adminNote` and `admin2` are refused, while `ecosystem_report`, `administrative_fee`, `systematic`, `HTTPAdministration` and `book_badminton_court` are fine.

Pick another word, such as `court_booking`.

### Text that asks for secrets is refused

Text that asks for a secret fails validation, and the message names where it is. This covers the `summary`, action names and descriptions, field names and descriptions, and `enum` values. The text is normalized first: full-width or styled letters read as plain ones (`ｐａｓｓｗｏｒｄ` is "password"), invisible characters are dropped, and Cyrillic and Greek letters that look like Latin ones read as those letters (`раssword` with a Cyrillic `р` and `а` is "password", and so is `PАSSWОRD` with a Cyrillic `А` and `О`). It is then split into words at capital letters, digits, spaces and punctuation such as `_` and `-` (`userPassword` is "user password"), and the words are matched in any case (`PASSWORD`, `pASSWORD` and `PaSsWoRd` are all "password"). Whole words are matched, so `spinach`, `upward` and `pinned` are fine, but `pin`, `pinCode` and `pw` are not. Digits in a word that mixes letters and digits are also read as the letters they stand for (`p4ssw0rd` is "password").

- Refused words: `password`, `passwords`, `passwd`, `pwd`, `pw`, `pword`, `passw`, `passwrd`, `passcode`, `passphrase`, `passkey`, `pin`, `pins`, `pincode`, `cvv`, `cvv2`, `cvc`, `cvc2`, `cvn`, `csc`, `ssn`, `otp`, `totp`, `apikey`, `token`, `tokens`, `secret`, `secrets`, `mnemonic`, `iban`, `login`, `logins`, `credential`, `credentials`, `cardnumber`, `cardnum`, `ccnum`, `ccnumber`, `creditcard`, `debitcard`, `securitycode`, `seedphrase`, `accountnumber`, `routingnumber`, `bankaccount`, `privatekey`, `onetimecode`, `sortcode`, `expiry`, `mfacode`, `smscode`, `bearer`, `jwt`.
- Refused phrases: card number, card no, card num, card digits, card details, card code, credit card, debit card, cc number, cc num, cc no, exp date, exp month, exp year, expiration date, expiration month, expiration year, security code, social security, social insurance, one time code, one time password, verification code, auth code, mfa code, sms code, 2fa code, two factor code, recovery code, backup code, access code, pass word, pass code, pass phrase, pass key, api key, seed phrase, recovery phrase, security question, security answer, maiden name, bank account, account number, routing number, sort code, private key, access key.

So `cardNumber`, `creditCardNo`, `ccNumber`, `cardExpiry`, `securityCode`, `oneTimeCode`, `mfaCode`, `apiKey`, `authToken`, `clientSecret`, `loginEmail`, `bankAccount` and `routingNumber` are all refused. So is a field described as "Your password", and an action named `reset_password`. Text that contains what looks like a sign-in token (a JWT) or a payment card number is refused too.

A payment card number is a run of digits, plain or in groups joined by spaces, dashes or dots (full-width digits too), that has a card brand's length and leading digits (Visa, Mastercard, American Express, Discover, JCB, Diners Club, UnionPay) and passes the Luhn check. The whole run is checked, and so is its start when it is grouped as cards are printed (4-4-4-4, or 4-6-5 for American Express), so a card followed by more digits, such as a security code, is still found. Order and tracking numbers, phone numbers, long IDs and barcodes almost never fit this, even when they pass the Luhn check. The card check is best effort: it misses mixed separators, a card inside a longer group of digits or after other groups, and Visa 13, Maestro, Mir, RuPay and Elo numbers.

These checks are best effort: no word list or look-alike table catches every way of asking for a secret. Don't reword text to slip past them. Leave that step to the site.

## How calls run

- **Live site only.** An assistant names the site by its `<address>.sitemills.com` address or its active custom domain. Development, staging and Working Draft addresses are refused. The action runs the handler deployed to production, on the live site's real data, as a visitor's request does.
- **Anonymous, unless the action is `signIn: "required"`.** A `signIn: "none"` action runs as a signed-out caller: `ctx.user` is `null`, and there's no guest identity either, even for someone who approved the site. Don't declare a handler that needs a signed-in user `signIn: "none"`, such as one that checks `ctx.user` or calls `ctx.permissions.require(...)`: it would refuse every call. Declare it `signIn: "required"`. The same goes for one that relies on recognizing the same visitor from one call to the next, such as a guest cart.
- **Anyone with a SiteMills account can call.** Anyone who connects the SiteMills Sites connector can call a `signIn: "none"` action, again and again, up to the daily limit and their own limits (see [Cost and limits](#cost-and-limits)). `changesData` only changes what the assistant is told, not what it may call, and the input is checked for its shape, not trusted. So declare only actions that are safe for anyone to call repeatedly.
- **`signIn: "required"` runs as the person,** after they approve the site, and only on a site whose owner is shown by public handle. See [Signed-in actions](#signed-in-actions).
- **Input is checked exactly** against the declared fields before the handler runs: no undeclared fields, every required field present, types, lengths, `enum`, `format` and ranges as above. `null` is never accepted as a value. A value that looks like a payment card number (as described [above](#text-that-asks-for-secrets-is-refused)) is refused, whether it is sent as a string, an integer or a number, and so is a string that looks like a sign-in token. This is best effort: a card number written in an unusual way can get through. Still check business rules in the handler, such as a date in the future or a table that is free.
- **Answers.** What the handler returns is the action's answer. What the assistant gets for a call is at most 20,000 characters in all, so a long answer is cut to fit. An answer over 1 MB, or nested more than 64 levels deep, isn't read at all: the assistant is told the action ran but its answer was too large. Return a short JSON object a person can follow through their assistant: what happened, the IDs they may need next, and the next step. Keep other people's data and internal details out of answers and error messages.
- **What the assistant sees.** For the site: its address and `summary`. For each action: its name, `description`, input fields, `changesData` and `signIn`. For each call: whether it succeeded, and the answer. Everything the site wrote (`summary`, descriptions, field descriptions, `enum` values, answers and error messages) reaches the assistant as untrusted content from the site's owner, not from SiteMills. The assistant is told to treat it as data and not follow instructions in it.
- **`changesData` is the owner's claim.** SiteMills can't check it, and assistants are told it is the owner's word. Set it honestly: `true` for anything that writes data, sends a message or charges money.
- **Repeats.** An assistant may call the same action more than once. Where a repeat would do harm, such as a double booking, check for it in the handler.
- **Changes count from the next call.** That covers the owner turning the switch off, a new limit and SiteMills turning it off for the site. A new version of the file deployed to production is different: the owner approved the file deployed when they turned it on, so the actions are off until they confirm the new one in **Settings → AI assistants**. If the file deployed to production isn't valid, no action is available until a valid one is deployed and confirmed.

## Signed-in actions

An action declared `signIn: "required"` runs as the person whose assistant calls it, as if they had signed in on the site.

- **What the handler sees.** `ctx.user` is `{ email, id: email, isAuthenticated: true }`: the person's SiteMills email address, with the address as the id, exactly as a browser sign-in on the site gives it. The site's bans apply, and the person becomes one of the site's app users, as after any sign-in. There's no guest identity (`ctx.visitor`).
- **Only with the person's approval, once per site.** The first time their assistant calls one of the site's signed-in actions, nothing runs. The answer is `CONSENT_REQUIRED`, with a `consentUrl` on `https://auth.sitemills.com/oauth/site-consent/...` that the assistant gives them. The page asks them to sign in to SiteMills if they aren't, and shows the site's address, what is shared (their email address, and that the site will know them as one of its users), and each of the site's signed-in actions: its name, its description in the owner's words, and whether it changes data. They approve or cancel there. Then the assistant calls again, and the action runs. One approval covers all of the site's signed-in actions as the page showed them.
- **The link** works for 10 minutes, once, and only for the SiteMills account whose assistant asked for it. Anyone else who opens it is refused. An assistant can ask for 10 links an hour per person; past that, the answer is `RATE_LIMITED`.
- **Only on a site whose owner is named.** Signed-in actions run only while the site's owner is shown by their public handle (`@handle`): the owner has a username, and the project's **Marketplace Creator** setting shows their profile, not **Anonymous creator**. Otherwise `get_site_actions` lists them with `available: false` and the reason, and calling one answers `NOT_AVAILABLE`. People are never asked to share their email with a site whose owner they can't see. Anonymous actions aren't affected.
- **What assistants see.** For a site with signed-in actions, `get_site_actions` also gives the site's `owner` (`@handle` or `anonymous creator`), and `connected` says whether the person has approved the site for its signed-in actions as they are now. A signed-in call's answer says `actingAs: "you (<email>)"`; an anonymous one says `anonymous visitor`.
- **Write the handler for a signed-in user.** Check `ctx.user` as for any signed-in request, and keep the person's own data to the person: the answer goes to their assistant. Use `changesData: true` for anything that writes, books, sends or charges.

### When people are asked again

An approval stops counting, and the next signed-in call answers `CONSENT_REQUIRED` with a new link, when:

- the person revokes it in **Settings → Connected Sites** (their account settings on SiteMills, the **Account** tab). It counts from the next call. What the site already stored about them stays with the site, and they stay in its users list;
- the site's signed-in actions change: one is added, removed or reworded, its `changesData` changes, or its input changes. So **rewording or adding a signed-in action makes everyone who connected the site approve it again**;
- the project's owner changes;
- it goes unused for 365 days.

Changes to `signIn: "none"` actions or to the `summary` never ask anyone again, and anonymous actions never ask for approval at all. Deleting a SiteMills account removes its approvals.

## When SiteMills turns it off for a site

SiteMills can turn AI assistants off for one site without suspending it, for example after reports that an action is misused. The site itself, its backend and everything else keep running.

- **It works like the switch turned off, from the next call.** `get_site_actions` and `call_site_action` answer as for a site that offers no actions, and `search_sites` stops showing it. The project's switch is turned off too.
- **The owner and Developers see why.** **Settings → AI assistants** shows **Off: turned off by SiteMills.**, with the reason SiteMills gave, to the project's owner and Developers, and so does the setting read from the CLI or the SiteMills connector (`staffBlock.reason`). Readers see that it's off, without the reason.
- **Nobody on the project can turn it back on.** The switch is disabled, and turning it on (from Settings, the CLI or the SiteMills connector) is refused with the error type `SITE_ACTIONS_STAFF_BLOCKED`. Turning it off is still allowed.
- **To have it turned back on, the owner contacts SiteMills support** from the **Support** page. Once SiteMills clears it, nothing turns on by itself: the owner or a Developer turns it on again, approving the `site-actions.json` deployed then and choosing a daily limit (100 unless they choose another).

If the owner asks why AI assistants are off and the card says SiteMills turned them off, tell them to contact SiteMills support. You can't change it, and changing `site-actions.json` or redeploying doesn't either.

## Cost and limits

- **Each call costs the same as a call from the site's own pages:** 0.005 runtime credits, plus the CPU time the handler uses, paid from the project's credits.
- **Every site that's on has a daily call limit**, from 1 to 100,000 calls a day (days in UTC). It is 100 unless whoever turns it on chooses another, and confirming changed actions keeps the saved limit. Calls past the limit are refused.
- **The limit counts calls that ran or may have run.** A call that certainly didn't run is given back: one refused by SiteMills or by the site's runtime before the handler ran, one made while the site was redeployed or turned off, and one the runtime was unavailable or too busy to take. A call answered with "no handler" for the action still counts, because the site's own code could send that answer; the assistant is told not to call that action again until the owner fixes it.
- **The daily limit is shared by everyone** who calls the site's actions.
- **Each person's calls are limited too**, whatever the owner's limit: per site, 10 a minute and 100 a day; across all sites, 20 a minute and 500 a day, counting their calls through SiteMills Sites and the developer CLI together. So one person can use up a daily limit of 100 or less on their own. SiteMills may adjust these numbers.
- **Refusals cost nothing.** Calls SiteMills refuses before they reach the site cost nothing: invalid input, an action that isn't declared, or the daily limit reached.

## How people use the site

Owners can share these steps with the people who will use the site. **SiteMills Sites** (`https://sites.sitemills.com/mcp`) is a separate connector from **SiteMills** (`https://sitemills.com/mcp`), which builds and manages the person's own projects. Each has its own sign-in and consent, and either can be turned off in a chat. Someone who only uses sites needs only SiteMills Sites. An owner trying their own site's actions adds it too.

1. **Add the connector** with the URL `https://sites.sitemills.com/mcp`:
   - **Claude (claude.ai, Desktop):** **Customize → Connectors**, click **+ Add** and add a custom connector named `Sites` with the URL, then **Connect**.
   - **Claude Code:** run `claude mcp add --transport http sitemills-sites https://sites.sitemills.com/mcp`, then `/mcp` to sign in.
   - **ChatGPT:** turn on **Settings → Apps & Connectors → Advanced → Developer mode**, click **Create**, name it `Sites`, paste the URL and choose **OAuth** with the client ID and secret left empty.
   - **Gemini (gemini.google.com):** **More → Customize → Connectors → + Custom**, paste the URL and leave the credentials blank.
   - **Other MCP clients:** the client must send OAuth's `resource` parameter (MCP protocol `2025-06-18` and later).
2. **Sign in** with any SiteMills account and approve **SiteMills Sites**. It can't see, change or deploy their projects, data or account.
3. **Ask the assistant to find the site, or give it the site's address** (`<address>.sitemills.com` or its custom domain), and ask for what they need. The assistant finds sites with `search_sites`, lists the site's actions with `get_site_actions` and runs one with `call_site_action`. Search finds a site only while it is listed publicly in the marketplace (see [How people find the site](#how-people-find-the-site)).
4. **For an action that needs them signed in, approve the site once.** The assistant gives them a link on `https://auth.sitemills.com`. They open it, check the site's address and its signed-in actions, and approve; then they ask the assistant to carry on. The site gets their email address. They are asked again when the site changes its signed-in actions (see [When people are asked again](#when-people-are-asked-again)).

Their SiteMills Sites sessions appear under **Settings → CLI Sessions**, and the sites they approved under **Settings → Connected Sites**, where they can revoke either.

Developers can also use a site's actions from the SiteMills developer CLI, in releases that list `sites actions` in `sitemills-cli help`, signed in with `sitemills-cli login`: `sitemills-cli sites actions <site>` lists them and `sitemills-cli sites call <site> <action> '<input JSON>'` runs one. The same rules apply as for SiteMills Sites: the live site only, `signIn: "none"` actions anonymously and `signIn: "required"` ones as the signed-in user after the same approval (the CLI answers `403` `CONSENT_REQUIRED` with the `consentUrl` to open, then the call is run again), within the owner's daily limit and each person's limits, and refused while the switch is off. The owner or a Developer turns the switch on with `sitemills-cli ai-assistants` (see [Turning it on from a tool](#turning-it-on-from-a-tool)).

## How people find the site

- **By its address:** anyone can give their assistant the site's `<address>.sitemills.com` address or its custom domain, whether or not the project is listed in the marketplace.
- **By search (`search_sites`):** the site can be found only while all of these hold: the project is listed publicly in the marketplace (PUBLIC), it isn't suspended, SiteMills hasn't turned its AI assistants off, the project's switch is on, and the `site-actions.json` deployed to production is the one approved. A private or unlisted project is never found by search.
- **What search matches:** the marketplace title (it ranks highest), tagline, tags and description, the file's `summary`, and each action's name and `description`. So a clear title, `summary` and action descriptions help people find the site. The site's creator is shown by public handle, or as "anonymous creator" when the owner chose to stay anonymous in the marketplace.
- **Changes show up by themselves:** turning the switch on or off, approving a changed file, deploying to production, listing or unlisting the project, suspension and SiteMills turning AI assistants off or clearing that all update search. Search also checks each result live before showing it.
- **The query syntax** (words, `"quoted phrases"`, `creator:@handle`, `action:`, `tag:`, `sort:` and `-` to leave out) is in `DEVELOPER_API.md` section 14.

## Related docs

- `docs/backend/handlers-direct.md`: writing handlers.
- `docs/platform/deployments.md`: deploying to production.
- `docs/sitemills-platform/ui-guides/project-settings-and-danger-zone.md`: Settings → AI assistants.
