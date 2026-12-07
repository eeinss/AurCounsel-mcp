# Tools

This document describes the public purpose and behavioral contract of AurCounsel MCP tools. **Exact schemas must come from the live MCP server.** This file intentionally does not invent field names that have not been verified.

The schemas and descriptions reproduced verbatim below were captured from a live `tools/list` against `https://mcp.clawplus.pro/mcp`. Response bodies come from live calls on the same endpoint, starting with one authorised `review_contract` submission of a synthetic contract, followed to `completed`. The descriptions and schemas were last re-captured from the live `tools/list` on 2026-10-18; the `fast_legal` description and schema and the `get_job` description reflect the service as deployed on 2026-10-20. Where a cell could not be captured, it is marked `UNRESOLVED` or `PENDING_AUTH` rather than filled in.

## Contract authority

For each tool, the authoritative order is:

1. live MCP tool discovery (`tools/list` or the equivalent exposed by the connected MCP client);
2. production request/response behavior;
3. this repository's documentation.

If this document differs from the machine-readable live contract, treat the difference as a documentation bug.

## Tool inventory (live capture)

For a key permitted every tool, `tools/list` returns exactly eighteen tools (a key permitted fewer sees only those; see [Keys](#keys-permitted-tools-and-prepaid-balance)):

```text
review_contract
draft_contract
compare_contracts
revise_contract
get_capabilities
fast_legal
get_job
get_artifact
get_article
search_statutes
search_judgments
search_interpretations
search_rulings
read_judgment
get_laws
list_law_changes
get_law_change
check_citations
```

No additional public tools exist beyond these eighteen. One of them is registered but **not open**: `revise_contract` answers every call with `PERMISSION_DENIED` (see its section). [`get_capabilities`](#get_capabilities) says which capabilities are open right now. `prompts/list` returns `{"prompts": []}` and `resources/list` returns `{"resources": []}`.

## Keys: permitted tools and prepaid balance

Each key is issued with the tools it may use and, for a prepaid key, a total balance; both can be changed by whoever issued it, and a change applies from the next request, with no reconnect needed.

- **Permitted tools.** `tools/list` lists only the tools the key may use. Calling any other tool returns `ok: false`, `error_code: "TOOL_NOT_PERMITTED"`, `context.tool` naming it: nothing is sent and no job is created. `get_capabilities`, `get_job` and `get_artifact` come with any of `review_contract`, `draft_contract`, `compare_contracts`, `revise_contract` or `fast_legal`; the lookups are granted together.
- **Prepaid balance.** A prepaid key starts a charged job (`model` / `level` `high` or `large`) only while its balance is above zero; the balance is its top-ups minus the settled `cost` of its jobs. At zero or below, such a call returns `ok: false`, `error_code: "QUOTA_EXCEEDED"`, `context.balance_micros` (micros of the currency in `cost`): nothing is sent and no job is created. Level `medium`, the lookups, `get_job` and `get_artifact` keep working, and a job already running is finished and settled, so a balance can end below zero. A key that is not prepaid has no balance limit.
- **A disabled key** is refused at the door like an unknown one: HTTP 401.

| `error_code` | Meaning | `context` |
|---|---|---|
| `TOOL_NOT_PERMITTED` | This key may not use this tool. | `tool` |
| `QUOTA_EXCEEDED` | This key's prepaid balance is used up; a charged job was not started. | `balance_micros` |

Every tool's `inputSchema` is a JSON Schema `object` whose `title` has the form `<tool_name>Arguments`. Optional parameters are declared as `anyOf: [<type>, {"type": "null"}]` with `"default": null` — that is, an optional parameter may be omitted or passed explicitly as `null`.

> **Server identifier vs. product name.** The live `initialize` response reports `serverInfo.name` as `legalos`, and the tool descriptions below use that same string for the engine. `legalos` is the **server identifier returned on the wire by the live MCP deployment** — a compatibility identifier for clients that key off `serverInfo.name`, not a product name. The product documented by this repository is **AurCounsel**. Strings emitted by the server are reproduced exactly as received and are never rewritten; this repository's own prose says AurCounsel throughout.

---

## `review_contract`

### Purpose

Submit a contract to AurCounsel for contract review.

### Expected lifecycle

```text
review_contract
-> job_id
-> get_job(job_id)
-> completed | failed
-> get_artifact(...) when completed
```

### Public guarantees

- The operation is asynchronous.
- A successful submission identifies a job.
- **One rule on every level.** `model` is optional and is a level: omitted (or `medium`) is the default; [`get_capabilities`](#get_capabilities) lists the levels open now under `capabilities.review.models` (`medium`, `high`, `large`), each with `review.<level>.enabled`. Every level reviews any contract, with the same parameters.
- **`represented_party` and `client_instructions` are required.** `represented_party` is the party of the contract to review for — the party as the contract names it, or 甲方 / 乙方, used as written; `client_instructions` is what the client wants from the review. A review is always for one party: a neutral `represented_party` (`neutral`, `中立`, `雙方`, `both parties` …) is refused with `INVALID_INPUT` (`context.field: "represented_party"`, `detail: "represented_party_neutral"`). A missing `represented_party` is refused with `detail: "represented_party_missing"`, a missing `client_instructions` with `context.field: "client_instructions"` (`detail: "client_instructions_missing"`).
- **`review_type` (optional).** For a contract of one of the types in `get_capabilities` `review.review_types` (104 types, each with its two parties: contract types such as 住宅租賃, 經銷, 買賣, 軟體開發委託, and the consumer standard-form contracts whose competent authority published 應記載及不得記載事項, such as 健身中心, 信用卡, 預售屋買賣, 國內團體旅遊 — read the list from `get_capabilities`; 保密協議 is a one-way non-disclosure agreement; 新車買賣 is the sale of a new car — another sale is 買賣) send `review_type`: the contract is then reviewed as that type, and `represented_party` must be one of its two parties in `review_types[].represented_parties` — there is no default party — or the call is refused (`INVALID_INPUT`, `context.field: "represented_party"`, `detail: "not_a_party_of_review_type"`, `accepted`). When the contract is one of these types — judged by its content, not only its title — send `review_type`, with one of that type's two parties as `represented_party`; when it is not, do not send `review_type`. A `review_type` outside that list is ignored and the contract is reviewed like any other.
- Each refusal comes before the document is used: nothing is sent and no job is created. A review is never switched to another level.
- **Cost:** a `high` or `large` review is charged by usage, as a `high` / `large` draft (`get_job` `cost`, `cost_status`); a review that does not complete costs nothing. `medium` is not charged.
- **Deliverables:** `review_comments` (the review opinion), `findings` (its important issues as JSON items), `revised_docx`, `clean_docx`, `redline`, `original`, `revised`, `memo`.
- **`redline`** is `revised_docx` shown as one continuous page with its tracked changes, as Word shows them: this review's changes and any already in the upload are styled apart, each with its author and date; Word's automatic clause numbers are shown and tables kept (headers and footers are not). **`original`** shows the upload; when it carries tracked changes they are shown the same way, and the page says the review read the text with them accepted. **`clean_docx`** is `revised_docx` with every tracked change accepted — the upload's and this review's — with no revision marks left; numbering, formatting, tables and comments are kept. A review completed before `clean_docx` existed lists it as not ready (`NOT_FOUND`, `detail: "review_has_no_clean_docx"`; accept all changes in `revised_docx` for the same text).
- **`revised_docx` is always a tracked-changes document.** It is the uploaded contract with this review's changes as tracked changes by the author named in `revision_author` — **AurCounsel** when it is not sent — (dated when the review ran), so each can be accepted or rejected in Word: accepting every change gives the revised contract this review proposes; rejecting only that author's gives back the upload as it was. Tracked changes already in the upload are kept, with their author and date; text the other side inserted and this review deletes is shown as this review's deletion inside their insertion, as Word shows it. When this review changes text the other side inserted, the whole of their insertion is deleted and the new text is inserted next to it — never pieces of this review's text inside theirs — so if they reject their own insertion the paragraph still reads. A change never cuts an English word or a number in two (it replaces the whole word or number); Chinese text is still marked character by character. A space added or removed between two English letters (an upload reading 「Partiesas」 where the review writes 「Parties as」) is a tracked change (added 2026-12-07); other layout whitespace — spacing in Chinese text, the tab after a clause number, trailing spaces — is still not a change. A clause number that Word generates (automatic numbering such as 1. / 1.1 / (a)) is not text: it is never typed into a paragraph or marked as a change, and a clause this review adds takes the document's own automatic numbering at the matching level. A paragraph this review does not change is left exactly as uploaded, and a review that changes nothing returns the upload itself. `revised` (the HTML view) shows the revised contract with every change accepted, and `original` shows the upload with its own tracked changes accepted — the text the review read. **`revision_author` (optional):** the author name of this review's tracked changes, e.g. the user's or the firm's name — leading and trailing spaces removed, 1 to 64 characters, no line break, tab or other control / invisible formatting character (otherwise `INVALID_INPUT`, `context.field: "revision_author"`, before a job is created). If it equals an author already in the upload, the two cannot be told apart by author in Word.
- **`existing_revisions` (optional; added 2026-12-07): the upload's own tracked changes.** With a `review_type` whose competent authority published 應記載及不得記載事項, the assessment is given that text, as the review is, and a change that conflicts with it or with a mandatory rule is recommended for rejection with the point it conflicts with. `accepted` — the default, also when omitted — is as before: the review reads the text with every tracked change already in the upload accepted and does not discuss them. `evaluate`: the review is the same, and in addition each of those changes (insertions and deletions someone already made in the Word file, typically the other side's counsel) is listed and assessed for `represented_party`. Each change: its type (`insert`, `delete`, or `replace` — a deletion beside an insertion), author, date, the clause it falls under, the text deleted and inserted; then its effect on the represented party, a recommendation (`accept`, `reject` or `accept_with_changes`, the last with suggested wording) and the reason. They appear as a **既有修訂** section in `review_comments` and `memo` (after the important issues) and as `findings.existing_revisions` (`status`, `total`, `evaluated`, `limit`, `not_assessed_counts` {`format_changes`, `moves`, `in_tables`}, and `items` [{`number`, `type`, `author`, `date`, `location`, `before`, `after`, `evaluated`, `not_evaluated_reason` (`no_answer` / `over_limit`), `impact`, `recommendation`, `reason`, `suggested_text`}]). At most 40 changes are assessed, in document order; the others are listed with their content as not assessed (`over_limit`), and a change the assessment did not answer is listed as not assessed (`no_answer`) — it is not retried. Formatting changes, moved text and changes inside tables are counted, not assessed; comments are not read. An upload with no such change gets exactly the result of `accepted`. `revised_docx`, `clean_docx`, `redline` and `original` are the same either way: the upload's changes are kept, never accepted or rejected for the user. The assessment runs at the same time as the review, at the same level, so it adds little or no waiting time; at `high` / `large` it is part of the same job's usage `cost`. Any other value is refused with `INVALID_INPUT` (`context.field: "existing_revisions"`, `accepted`) before a job is created. The response of a call that sent it echoes `existing_revisions`.
- **Scanned PDFs.** A scanned PDF, or a PDF with some scanned pages, is accepted: the pages without a text layer are read from their images, in the contract's own script (a simplified-Chinese contract stays simplified), the other pages as before; reading a scan adds roughly ten seconds to a minute. The review opinion of such a contract opens with 「本合約由掃描檔辨識,金額、日期、名稱請對照原件。」 — amounts, dates and names read from a scan should be checked against the original. A scan that cannot be read (or one over 200 scanned pages) is refused before a job is created, with `UPSTREAM_REJECTED` (`upstream_status: 400`). In `revised_docx` (added 2026-12-07), a change on a scanned page that only adds or corrects punctuation the scan misread (a missing 。, ° read for 。, full-width / half-width) is a tracked change by the author **辨識修正** (**OCR correction** in a contract without Chinese), apart from this review's other changes, so all of them can be accepted at once in Word; `redline` styles them apart with their own legend entry. A missing or wrong character is an ordinary change. `clean_docx` is unaffected; `revision_author` names only the ordinary changes.
- **Supplemental findings (`get_job` `supplement`).** A completed review may still have a supplemental check running: `supplement` is `pending` while it runs (the `memo` and `review_comments` you download then do not have its findings yet), `attached` once they include them (download them again if you fetched them while it was `pending`), `none` when there is nothing to add, `failed` when the check did not finish (the delivered review stands as it is). Poll `get_job` until it is no longer `pending`. A `high` / `large` review's `cost` is final once `supplement` is no longer `pending`.
- Completed deliverables are retrieved through the artifact interface.
- A failed job must not expose partial/generated internal artifacts as completed deliverables.

### Live description (verbatim)

```text
Submit one contract for full LegalOS review.

    Returns immediately with a job_id; the review runs in the background and
    takes minutes. Poll get_job with that job_id.

    The document arrives one of two ways, and the call must use exactly one of
    them: `file_ref`, the handle returned by POSTing the document to `/upload`,
    or `file_b64`, the document base64-encoded in this argument. Supplying both
    is refused and so is supplying neither — neither one is a default and
    neither falls back to the other, so which document was reviewed is never a
    question about precedence.

    Args:
        file_name: Original file name, used as a label on the review. Required
            on both paths: it labels the review, and it is not what identifies
            the document — that is done by content.
        file_ref: A handle from `/upload`, held for a limited time, usable only
            by the caller that uploaded it. The document was identified and
            checked when it was uploaded; that result is what this review uses.
        file_b64: The document, base64-encoded. .docx, .pdf and .doc are
            accepted and are identified by content, not by file name.
        represented_party: Required, at every level: the party of the contract to
            review for — the party as the contract names it (e.g. 出租人, 委託人),
            or 甲方 / 乙方 — used as written. A review is always for one party:
            neutral ('neutral', '中立', 'both parties' …) is refused with
            INVALID_INPUT. With review_type it must be one of that type's two
            parties (review_types[].represented_parties). Omitted, the call is
            refused with INVALID_INPUT before anything is sent.
        model: Optional. The review level: medium (the default), high or large.
            get_capabilities lists the levels open now
            (capabilities.review.models) and those built
            (implemented_models). A built level that is not open is refused
            with PERMISSION_DENIED before the document is read; any other value
            with INVALID_INPUT. Every level reviews any contract, with the same
            parameters. The review is never switched to another level.
        review_type: Optional. One of get_capabilities review.review_types,
            which lists every type with its two parties — contract types such
            as 住宅租賃 / 經銷 / 買賣 / 軟體開發委託, and the consumer
            standard-form contracts whose competent authority published
            應記載及不得記載事項, such as 健身中心 / 信用卡 / 預售屋買賣 /
            國內團體旅遊 (新車買賣 is the sale of a new car; another sale is
            買賣): the contract is reviewed as that type,
            for one of its two parties. When the contract is one of these types — judge
            by its content, not only its title — send review_type, with one of
            that type's two parties as represented_party; when it is not, do
            not send review_type. Any other value is ignored and the contract
            is reviewed like any other.
        client_instructions: Required, at every level: the client's
            instructions for this review, in your own words (what the client
            wants from it). Omitted, the call is refused with INVALID_INPUT
            before anything is sent.
        revision_author: Optional. The author name shown on this review's
            tracked changes in revised_docx — e.g. the user's or the firm's
            name. Leading and trailing spaces are removed; 1 to 64 characters,
            no line break, tab or other control / invisible formatting
            character; otherwise refused with INVALID_INPUT (field
            revision_author) before anything is sent. Omitted, the author is
            AurCounsel. The upload's own tracked changes keep their author and
            date; if this name equals an author already in the upload, Word
            cannot tell the two apart by author.
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "file_name": {
      "title": "File Name",
      "type": "string"
    },
    "file_b64": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File B64"
    },
    "file_ref": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File Ref"
    },
    "represented_party": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Represented Party"
    },
    "model": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Model"
    },
    "review_type": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Review Type"
    },
    "client_instructions": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Client Instructions"
    },
    "revision_author": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Revision Author"
    }
  },
  "required": [
    "file_name",
    "represented_party",
    "client_instructions"
  ],
  "title": "review_contractArguments",
  "type": "object"
}
```

### Success response shape

The response to a submission has this shape (the job identifier replaced with `<JOB_ID>`):

```json
{
  "ok": true,
  "job_id": "<JOB_ID>",
  "capability": "review",
  "status": "submitted",
  "file_name": "agreement.docx",
  "detected_kind": "docx",
  "represented_party": "甲方",
  "review_type": null,
  "model": "medium"
}
```

| Field | Note |
|---|---|
| `ok` | `true`. |
| `job_id` | The handle. See the sensitivity note below. |
| `capability` | `review` for this tool. |
| `status` | `submitted` — the submission response reports the job's initial state directly. |
| `file_name` | Echo of the `file_name` argument. |
| `detected_kind` | The type the server identified from content, not from the file name. |
| `represented_party` | The party the review is for, as sent. |
| `review_type` | The review type used, or `null`. |
| `model` | The level asked for (`medium` when omitted). |

> **Treat `job_id` as sensitive.** The server `instructions` call it "the only handle to that job" and say to treat it as a credential. Anyone holding it can read that job's state and request its deliverables. Do not paste a real `job_id`, or any artifact reference or URL returned alongside it, into a public issue, log, or chat.

**Earlier capture.** A first documentation pass captured a submission that sent `requested_jurisdiction` and received `jurisdiction`, `represented_party_sent` and `contract_type_hint` in the response; those arguments and fields are no longer part of `review_contract`.

### Invalid-request error shape

Two distinct layers were observed on the read-only tools and apply here as well; see [errors.md](errors.md) for exact envelopes:

- a missing required argument is a **tool error** (`isError: true`) carrying a pydantic validation message;
- an argument that is present but unusable is an **application error returned as a successful call** (`isError: false`, body `{"ok": false, "error_code": "INVALID_INPUT", ...}`).

### Verified example

A submission looks like this. The JSON-RPC envelope is the same as every other call on this page — `{"jsonrpc":"2.0","id":<n>,"method":"tools/call","params":{"name":"review_contract","arguments":{...}}}`. The `arguments` object sent was:

```json
{
  "file_name": "synthetic_service_agreement.docx",
  "file_b64": "<base64 of a .docx>",
  "represented_party": "甲方",
  "client_instructions": "請從甲方的立場審閱這份契約。"
}
```

`file_b64` is the only redacted value: it is the document itself, and its literal content is not a fact about the interface. Everything else is verbatim. The response is the body shown above; the resulting job was then polled to a terminal state with `get_job` — see [job-lifecycle.md](job-lifecycle.md) for the full observed sequence.

This page does not carry a copy-pasteable submission command. Sending one creates a real job. The `curl` page marks its submission block **NOT EXECUTED** for the same reason; see [../examples/curl.md](../examples/curl.md).

---

## `draft_contract`

### Purpose

Submit a contract drafting request to AurCounsel.

### Public guarantees

- The operation is asynchronous unless the live schema explicitly states otherwise.
- A successful submission identifies a job.
- Final drafting deliverables are retrieved only after successful completion.

### Live description (verbatim)

```text
Draft a new contract or legal document with LegalOS.

    Returns immediately with a job_id; the drafting runs in the background and
    takes minutes. Poll get_job with that job_id. A finished draft is one of
    three outcomes (get_job draft.outcome): drafted (the contract), declined
    (the request should not be drafted, e.g. an unlawful transaction; the
    reasons are in draft_summary) or needs_input (the request lacks or
    contradicts what the contract needs; draft.questions lists what to ask the
    user — submit again with the answers). Only drafted has draft_html /
    draft_docx. A document (doc_type) is written whole: a fact the request
    does not give — case number, party, address, date, amount, evidence —
    stays a [待補] mark in it, so a document is drafted or declined, never
    needs_input; its citations are looked up like a contract's (citations).

    Any field left blank is written into the document as a placeholder such as
    [甲方] and is not invented by the engine, so it is better to omit a term you
    do not know than to guess it.

    Args:
        subject: What the document is about — the subject matter or service
            being contracted for. Required on every draft.
        contract_type: The kind of contract, e.g. '委任契約', 'nda', '电商合同'.
            Required when drafting a contract, which is the default; omit it
            only together with a doc_type that is not a contract.
        party_a: Name of 甲方. Blank leaves a [甲方] placeholder.
        party_b: Name of 乙方. Blank leaves a [乙方] placeholder.
        amount: Contract amount, in your own wording. Blank leaves a placeholder.
        term: Contract term or duration. Blank leaves a placeholder.
        special: Any special requirements the document must cover.
        doc_type: For a court or lawyer's document rather than a contract,
            e.g. 聲請書 / 起訴狀 / 答辯狀 / 存證信函 / 律師函 / 委任狀 / 和解書.
            Omit for a contract.
        requested_jurisdiction: Governing law to draft under. 'hk' is accepted
            but LegalOS has no Hong Kong jurisdiction, so it is drafted as
            'other' and the response says the request was degraded. Required:
            omitting it is refused with MISSING_FIELD (context.field
            'jurisdiction') before anything is sent — ask the user.
            Pass it only when the user has stated the governing law. Do not
            infer it from the currency, a company's location, an address, the
            place of performance or a court name; if the user has not said it,
            ask the user.
        represented_party: Required for a contract (doc_type omitted): which side the document is being drafted for, in
            your own words; neutral drafts for both sides in balance. Omitting it for a contract is refused with INVALID_INPUT. LegalOS works on position, so this must resolve to
            one of party_a (甲方), party_b (乙方) or neutral. A role such as
            'supplier' or 'licensor' does not resolve: which position holds
            that role is a fact about this document, and nothing here can read
            it, so the call is refused with PARTY_CONFIRMATION_REQUIRED and you
            are asked which position the client holds.
            Pass it only when the user has said which side they represent; do
            not infer it from the same kind of clues, ask the user instead.
        model: Optional. The drafting level: medium (the default; free), high or large.
            省略 model 時為 medium(擬約預設)。三個等級都可擬任何合約與書狀、函件等文件,代表甲方、乙方或中立,
            法域 taiwan / mainland / other 皆可;high、large 為較高等級,依用量計費。
            A level that is built but not open now (in get_capabilities implemented_models, not in models) is refused with
            PERMISSION_DENIED; any other value with INVALID_INPUT. A request is never switched to another level.
        language: Optional, contracts only: 'en' writes the whole contract and its notes in English; 'zh_en' writes each
            clause in Chinese followed by its English (notes in Chinese). Omitted: the jurisdiction's own (taiwan 繁體,
            mainland 简体). Every level. The type checklists behind the drafts were validated in Chinese only. A
            doc_type document with a language is refused with INVALID_INPUT.

    Examples (one Taiwan request; the two calls differ only in model):

        1. Level omitted (medium):
            draft_contract(subject='會員系統的開發與上線', contract_type='軟體開發委託合約',
                           party_a='甲山零售股份有限公司', party_b='乙川數位有限公司',
                           amount='新臺幣一百二十萬元(未稅)', term='自簽約日起六個月',
                           special='分三期付款;系統上線後提供三個月保固。',
                           requested_jurisdiction='taiwan', represented_party='party_a')

        2. large (a contract for one party, Taiwan):
            draft_contract(subject='住家室內裝修工程', contract_type='室內裝修工程承攬契約',
                           party_a='王小明', party_b='乙川室內裝修有限公司',
                           amount='新臺幣八十萬元(含稅)', term='自開工日起六十日',
                           special='分三期付款;完工驗收後保固一年。',
                           requested_jurisdiction='taiwan', represented_party='party_a',
                           model='large')
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "subject": {
      "title": "Subject",
      "type": "string"
    },
    "contract_type": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Contract Type"
    },
    "party_a": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Party A"
    },
    "party_b": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Party B"
    },
    "amount": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Amount"
    },
    "term": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Term"
    },
    "special": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Special"
    },
    "doc_type": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Doc Type"
    },
    "requested_jurisdiction": {
      "anyOf": [
        {
          "enum": [
            "taiwan",
            "mainland",
            "hk",
            "other"
          ],
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Requested Jurisdiction"
    },
    "represented_party": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Represented Party"
    },
    "model": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Model"
    },
    "language": {
      "anyOf": [
        {
          "enum": [
            "en",
            "zh_en"
          ],
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Language"
    }
  },
  "required": [
    "subject"
  ],
  "title": "draft_contractArguments",
  "type": "object"
}
```

`subject` is the only schema-required field. The server also requires, without the JSON Schema saying so: `contract_type` when drafting a contract, and **`requested_jurisdiction` for every draft** — a draft without it is refused with `MISSING_FIELD` and `context.field: "jurisdiction"` before anything is sent (no job is created). Ask the user for the governing law rather than inferring it.

**`represented_party` is required for a contract** (any draft without `doc_type`). The server refuses a contract draft without it with `INVALID_INPUT`. The live description says so, but its last sentence still reads "Omit to draft neutrally"; that sentence is out of date. To draft for both sides in balance, send `represented_party: "neutral"`.

`model` is optional and is a level: `medium` (the default), `high` or `large`. `get_capabilities` lists the levels open now under `capabilities.draft.models` (on 2026-10-20: `medium`, `high`, `large`) and the levels built under `implemented_models`. A built level that is not open is refused with `PERMISSION_DENIED`, `context: {"capability": "draft", "model": ...}`, with no job created; any other value with `INVALID_INPUT`.

- **Every level** (omitted / `medium`, `high`, `large`) drafts any contract or document — for either party or neutral (`represented_party`), under any of `draft.jurisdictions` (`taiwan`, `mainland`, `other`). A request is **never switched to another level**.

`language` is optional and for contracts only (`get_capabilities` lists the values under `draft.languages`): `en` writes the whole contract and its notes in English; `zh_en` writes each clause in Chinese followed by its English, notes in Chinese. Omitted, the contract is in the jurisdiction's own script (taiwan 繁體, mainland 简体). Every level. The type checklists behind the drafts were validated in Chinese only. A `language` with a `doc_type` document, or a value outside the list, is refused with `INVALID_INPUT` (`context.field: "language"`).

A `subject` with no text (only punctuation or spaces) is refused with `INVALID_INPUT`, `context: {"field": "subject", "reason": "no text"}`, before anything is sent.

A document (`doc_type`) is written whole: a fact the request does not give — case number, party, address, date, amount, evidence — stays a `[待補]` mark in it, so a document is `drafted` or `declined`, never `needs_input`; its citations are looked up like a contract's. A finished draft says what it is in `get_job` → `draft.outcome`: `drafted` (the contract: `draft_html`, `draft_docx`, `draft_summary`), `declined` (not drafted — the request should not be, e.g. an unlawful transaction; `draft_summary` carries the reasons) or `needs_input` (not drafted — the request lacks or contradicts what the contract needs; `draft.questions` lists what to ask the user, the full reply is `draft_summary`; submit again with the answers). For `declined` and `needs_input`, `draft_html` / `draft_docx` are not ready and answer `NOT_FOUND` `draft_not_drafted`. Both are `completed`, not `failed`. A contract that stops mid-sentence is not delivered: the job fails.

### Success response shape and `job_id` path

**PENDING_AUTH.** Calling this tool creates a real job in the production system. The single submission executed during this verification pass went to `review_contract`; `draft_contract` was not called. The `job_id` path documented for `review_contract` is the MCP result shape and is very likely shared, but that is an inference, not a reading, and the rest of the body — which fields a `draft` submission echoes back — was not observed and is not guessed here.

### Verified example

**PENDING_AUTH** — no `draft_contract` request was executed.

---

## `compare_contracts`

### Purpose

Compare two versions of a contract. The comparison reads both documents whole and lists every substantive difference — the clause, what each version says, its effect and a recommendation — then an overall opinion. With `represented_party` the effects and recommendations are for that party; without it, or with a neutral wording, both parties' are given. Every level (`medium`, `high`, `large`); `high` and `large` are charged by usage, as `review_contract` is.

### Public guarantees

- The comparison request produces a job identifier on successful submission.
- The job lifecycle is observed with `get_job`.
- Completed comparison deliverables are retrieved through `get_artifact`.

### Live description (verbatim)

```text
Compare two versions of a contract and report what changed.

    The comparison reads both documents whole and lists every substantive
    difference — the clause, what each version says, its effect and a
    recommendation — then an overall opinion (compare_synthesis / compare_memo);
    compare_redline shows the paragraph-level changes. With represented_party
    the effects and recommendations are for that party; without it (or with a
    neutral wording) both parties' are given. Two documents together too long
    for the level fail the job with failure.error_code INPUT_TOO_LONG (with
    input_tokens and limit_tokens), before any model is called; nothing is split.

    Returns immediately with a job_id; the comparison runs in the background and
    takes minutes. Poll get_job with that job_id.

    Both documents must be .docx. Unlike review, .pdf and .doc are not accepted
    here — the comparison pipeline reads Word documents only, and a file of
    another type is refused by content rather than by file name.

    The two documents arrive the same way as each other: either both as handles
    from `/upload` (`file_a_ref` with `file_b_ref`) or both as base64
    (`file_a_b64` with `file_b_b64`). A call that mixes the two is refused, as
    is one that gives both transports for a side or neither. The names are
    always required; they are labels, and they are not what identifies a
    document.

    Args:
        file_a_name: Original file name of the first contract, used as a label.
        file_b_name: Original file name of the second contract, used as a label.
        file_a_b64: The first contract, base64-encoded .docx.
        file_b_b64: The second contract, base64-encoded .docx.
        file_a_ref: Handle from `/upload` for the first contract.
        file_b_ref: Handle from `/upload` for the second contract.
        model: Optional. The level: medium (the default), high or large; get_capabilities lists
            the levels offered. Never switched to another level.
        represented_party: Optional. The party you act for, in your own words
            (e.g. 承租人, 買方, the company's name); omitted or neutral = both sides.
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "file_a_name": {
      "title": "File A Name",
      "type": "string"
    },
    "file_b_name": {
      "title": "File B Name",
      "type": "string"
    },
    "file_a_b64": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File A B64"
    },
    "file_b_b64": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File B B64"
    },
    "file_a_ref": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File A Ref"
    },
    "file_b_ref": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File B Ref"
    },
    "model": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Model"
    },
    "represented_party": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Represented Party"
    }
  },
  "required": [
    "file_a_name",
    "file_b_name"
  ],
  "title": "compare_contractsArguments",
  "type": "object"
}
```

`file_a_name` and `file_b_name` are always required. The two documents arrive the same way: either both inline (`file_a_b64` with `file_b_b64`) or both by reference from [`/upload`](#uploading-a-document-upload) (`file_a_ref` with `file_b_ref`). A call that mixes the two, or gives both or neither for one side, is refused with `INVALID_INPUT`. `represented_party` is optional, in your own words (e.g. 承租人, 買方, a company's name); omitted or a neutral wording compares for both sides. There are no enums. Both inputs must be `.docx` — unlike `review_contract`, `.pdf` and `.doc` are refused, by content rather than by file name.

### Success response shape and `job_id` path

`{ok: true, job_id, capability: "compare", status, file_a_name, file_b_name, model, represented_party}` — `job_id` is at the top level; `represented_party` is as sent, `null` for both sides. Poll `get_job`; a completed compare has `compare_redline`, `compare_memo` and `compare_synthesis`. Two documents together too long for the level fail the job before any model is called, with `failure.error_code` `INPUT_TOO_LONG` and the numbers. Observed live on 2026-11-05 (level medium, a represented party): completed, all three artifacts ready.

### Verified example

```json
{"ok": true, "job_id": "<job_id>", "capability": "compare", "status": "<status>", "file_a_name": "A.docx", "file_b_name": "B.docx", "model": "medium", "represented_party": "承租人"}
```

---

## `revise_contract`

### Purpose

**Not open.** Every call — with or without `model` — returns `ok: false`, `error_code: "PERMISSION_DENIED"`, `context.capability: "revise"`, before any document is read: nothing is sent, no job is created and no model is called. The capability is implemented on the service and is listed by [`get_capabilities`](#get_capabilities) with `enabled: false`, `implemented: true`; when it opens, that listing changes and this tool starts accepting calls.

Jobs submitted before the tool was withdrawn on an earlier date can still be read by the identity that submitted them: `capability: "revise"`, a `revision` block (`outcome`: `applied`, `blocked` or `needs_clarification`, with `reason` when not applied), and for an applied revision `revised_docx` and `redline_docx` through `get_artifact`.

### Live description (verbatim)

```text
Apply a requested change to one contract and produce the revised document.

    Not open yet: while the service's capability table has this capability
    disabled (see get_capabilities), every call is refused with
    PERMISSION_DENIED before any document is read — nothing is sent, no job is
    created and no model is called.

    Returns immediately with a job_id; the revision runs in the background and
    takes minutes. Poll get_job with that job_id, then read the result with
    get_artifact.

    The document arrives one of two ways, and the call must use exactly one of
    them: `file_ref`, the handle returned by POSTing the document to `/upload`,
    or `file_b64`, the document base64-encoded in this argument. Supplying both
    is refused and so is supplying neither — neither one is a default and
    neither falls back to the other, so which document was revised is never a
    question about precedence.

    Every call is a first revision of the document it carries: the document sent
    here is a new source, so the revision is made against those bytes and not
    against anything an earlier call revised. To revise a revision, send the
    revised document back in a new call.

    Two outcomes are not failures and are reported by get_job rather than as
    errors: the change may be *blocked*, meaning a revised document was produced
    but is not deliverable, and it may *need clarification*, meaning the request
    could not be located in this contract. In both cases the job completes and
    there is no revised document to download; the reason comes back with the job.

    Args:
        file_name: Original file name, used only as a label. Required on both
            paths; it is not what identifies the document — that is done by
            content.
        revision_text: What to change, in your own words, e.g.
            '第三條的期間改成 12 個月' or 'strike the exclusivity clause'. This
            is the instruction the engine works from, so a request naming the
            clause and the wanted outcome is located more often than a general
            one. Required on every call.
        file_ref: A handle from `/upload`, held for a limited time, usable only
            by the caller that uploaded it.
        file_b64: The document, base64-encoded. .docx only — a revision
            produces a new .docx version of a .docx, and the kind is identified
            by content, not by file name.
        model: Optional. The level: medium (the default), high or large; get_capabilities lists
            the levels offered. Never switched to another level.
        revision_author: Optional. The author name shown on this revision's
            tracked changes in redline_docx, under the same rules as
            review_contract's revision_author (1 to 64 characters, no control
            or invisible formatting character; otherwise INVALID_INPUT).
            Omitted, the author is AurCounsel, as for review_contract.
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "file_name": {
      "title": "File Name",
      "type": "string"
    },
    "revision_text": {
      "title": "Revision Text",
      "type": "string"
    },
    "file_b64": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File B64"
    },
    "file_ref": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File Ref"
    },
    "model": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Model"
    },
    "revision_author": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Revision Author"
    }
  },
  "required": [
    "file_name",
    "revision_text"
  ],
  "title": "revise_contractArguments",
  "type": "object"
}
```

---

## `get_capabilities`

### Purpose

Read what this deployment offers right now. Read-only: it creates no job and calls no model. Everything it returns is read from the service's own capability table at call time — the same table that opens or closes a tool.

### When the `medium` level is not open (added 2026-12-07)

The `medium` level can be closed for a time while `high` and `large` stay open. Then, for every open capability (`draft`, `review`, `compare`, `fast_legal`):

- `capabilities.<capability>.models` lists only `high` and `large`; `implemented_models` still lists `medium`; `<capability>.medium.enabled` is `false`.
- `capabilities.<capability>.default_model` is `null`: there is no default level.
- A call that asks for `medium`, **or that omits the level**, returns `ok: false`, `error_code: "PERMISSION_DENIED"`, `context: {"capability": ..., "model": "medium"}` — nothing is sent, no job is created and no model is called. It is never moved to `high` or `large`, which are charged: choose one of them explicitly.
- Jobs already running finish. When `medium` opens again, `models` lists it and `default_model` is `medium` again.

`capabilities.fast_legal` (added 2026-12-07) has the same fields as the other capabilities and lists the levels `fast_legal` accepts now.

### Response (live, 2026-10-27)

The `review_types` lists in these examples show the first 30 types without `description`; since 2026-11-03 the live list has 104, and each entry also carries a one-sentence `description` — the contracts it fits and how it differs from similar types — for example:

```json
{"type": "生前殯葬服務（自用型）", "represented_parties": ["消費者", "殯葬服務業者"], "description": "消費者為自己購買，於本人死亡後由其指定的契約執行人執行、業者提供殯葬服務的生前契約；為親屬購買的見「生前殯葬服務（家用型）」。"}
```

```json
{
  "ok": true,
  "draft": {
    "jurisdictions": [
      "taiwan",
      "mainland",
      "other"
    ],
    "represented_party": [
      "party_a",
      "party_b",
      "neutral"
    ],
    "medium": {
      "enabled": true
    },
    "large": {
      "enabled": true
    },
    "high": {
      "enabled": true
    }
  },
  "review": {
    "review_types": [
      {
        "type": "住宅租賃",
        "represented_parties": [
          "承租人",
          "出租人"
        ]
      },
      {
        "type": "國外團體旅遊",
        "represented_parties": [
          "旅客",
          "旅行業者"
        ]
      },
      {
        "type": "搬家服務",
        "represented_parties": [
          "委託搬家服務之消費者",
          "搬家業者"
        ]
      },
      {
        "type": "經銷",
        "represented_parties": [
          "經銷商",
          "供應商"
        ]
      },
      {
        "type": "買賣",
        "represented_parties": [
          "買受人",
          "出賣人"
        ]
      },
      {
        "type": "軟體開發委託",
        "represented_parties": [
          "委託方",
          "受託開發方"
        ]
      },
      {
        "type": "合夥",
        "represented_parties": [
          "非執行業務合夥人",
          "執行業務合夥人"
        ]
      },
      {
        "type": "收購意向書",
        "represented_parties": [
          "出售股東",
          "收購方"
        ]
      },
      {
        "type": "保證",
        "represented_parties": [
          "保證人",
          "債權人"
        ]
      },
      {
        "type": "金錢借貸",
        "represented_parties": [
          "貸與人",
          "借用人"
        ]
      },
      {
        "type": "最高限額抵押",
        "represented_parties": [
          "抵押人",
          "抵押權人"
        ]
      },
      {
        "type": "會計師委任",
        "represented_parties": [
          "委任人",
          "受任人"
        ]
      },
      {
        "type": "不動產附負擔贈與",
        "represented_parties": [
          "贈與人",
          "受贈人"
        ]
      },
      {
        "type": "勞動契約",
        "represented_parties": [
          "受僱人",
          "雇主"
        ]
      },
      {
        "type": "冷鏈運送",
        "represented_parties": [
          "託運人",
          "運送人"
        ]
      },
      {
        "type": "保密協議",
        "represented_parties": [
          "接收方",
          "揭露方"
        ]
      },
      {
        "type": "不動產委託銷售",
        "represented_parties": [
          "委託人",
          "不動產經紀業者"
        ]
      },
      {
        "type": "資訊系統維運與代管服務",
        "represented_parties": [
          "服務使用方",
          "服務提供方"
        ]
      },
      {
        "type": "室內裝修工程承攬",
        "represented_parties": [
          "定作人",
          "承攬人"
        ]
      },
      {
        "type": "交通事故損害賠償和解",
        "represented_parties": [
          "受害人",
          "加害人"
        ]
      },
      {
        "type": "銷售代理・居間",
        "represented_parties": [
          "委託方",
          "代理商"
        ]
      },
      {
        "type": "設備維護保養",
        "represented_parties": [
          "設備使用方",
          "維護廠商"
        ]
      },
      {
        "type": "健身中心",
        "represented_parties": [
          "消費者",
          "健身中心業者"
        ]
      },
      {
        "type": "短期補習班",
        "represented_parties": [
          "學生",
          "短期補習班"
        ]
      },
      {
        "type": "婚紗攝影服務",
        "represented_parties": [
          "消費者",
          "婚紗攝影業者"
        ]
      },
      {
        "type": "新車買賣",
        "represented_parties": [
          "買受人",
          "出賣人"
        ]
      },
      {
        "type": "國內團體旅遊",
        "represented_parties": [
          "旅客",
          "旅行業者"
        ]
      },
      {
        "type": "殯葬服務",
        "represented_parties": [
          "消費者",
          "殯葬服務業者"
        ]
      },
      {
        "type": "安養",
        "represented_parties": [
          "消費者",
          "安養機構"
        ]
      },
      {
        "type": "路外停車場租用",
        "represented_parties": [
          "停車位租用人",
          "停車場經營業者"
        ]
      }
    ],
    "medium": {
      "enabled": true
    },
    "large": {
      "enabled": true,
      "review_types": [
        {
          "type": "住宅租賃",
          "represented_parties": [
            "承租人",
            "出租人"
          ]
        },
        {
          "type": "國外團體旅遊",
          "represented_parties": [
            "旅客",
            "旅行業者"
          ]
        },
        {
          "type": "搬家服務",
          "represented_parties": [
            "委託搬家服務之消費者",
            "搬家業者"
          ]
        },
        {
          "type": "經銷",
          "represented_parties": [
            "經銷商",
            "供應商"
          ]
        },
        {
          "type": "買賣",
          "represented_parties": [
            "買受人",
            "出賣人"
          ]
        },
        {
          "type": "軟體開發委託",
          "represented_parties": [
            "委託方",
            "受託開發方"
          ]
        },
        {
          "type": "合夥",
          "represented_parties": [
            "非執行業務合夥人",
            "執行業務合夥人"
          ]
        },
        {
          "type": "收購意向書",
          "represented_parties": [
            "出售股東",
            "收購方"
          ]
        },
        {
          "type": "保證",
          "represented_parties": [
            "保證人",
            "債權人"
          ]
        },
        {
          "type": "金錢借貸",
          "represented_parties": [
            "貸與人",
            "借用人"
          ]
        },
        {
          "type": "最高限額抵押",
          "represented_parties": [
            "抵押人",
            "抵押權人"
          ]
        },
        {
          "type": "會計師委任",
          "represented_parties": [
            "委任人",
            "受任人"
          ]
        },
        {
          "type": "不動產附負擔贈與",
          "represented_parties": [
            "贈與人",
            "受贈人"
          ]
        },
        {
          "type": "勞動契約",
          "represented_parties": [
            "受僱人",
            "雇主"
          ]
        },
        {
          "type": "冷鏈運送",
          "represented_parties": [
            "託運人",
            "運送人"
          ]
        },
        {
          "type": "保密協議",
          "represented_parties": [
            "接收方",
            "揭露方"
          ]
        },
        {
          "type": "不動產委託銷售",
          "represented_parties": [
            "委託人",
            "不動產經紀業者"
          ]
        },
        {
          "type": "資訊系統維運與代管服務",
          "represented_parties": [
            "服務使用方",
            "服務提供方"
          ]
        },
        {
          "type": "室內裝修工程承攬",
          "represented_parties": [
            "定作人",
            "承攬人"
          ]
        },
        {
          "type": "交通事故損害賠償和解",
          "represented_parties": [
            "受害人",
            "加害人"
          ]
        },
        {
          "type": "銷售代理・居間",
          "represented_parties": [
            "委託方",
            "代理商"
          ]
        },
        {
          "type": "設備維護保養",
          "represented_parties": [
            "設備使用方",
            "維護廠商"
          ]
        },
        {
          "type": "健身中心",
          "represented_parties": [
            "消費者",
            "健身中心業者"
          ]
        },
        {
          "type": "短期補習班",
          "represented_parties": [
            "學生",
            "短期補習班"
          ]
        },
        {
          "type": "婚紗攝影服務",
          "represented_parties": [
            "消費者",
            "婚紗攝影業者"
          ]
        },
        {
          "type": "新車買賣",
          "represented_parties": [
            "買受人",
            "出賣人"
          ]
        },
        {
          "type": "國內團體旅遊",
          "represented_parties": [
            "旅客",
            "旅行業者"
          ]
        },
        {
          "type": "殯葬服務",
          "represented_parties": [
            "消費者",
            "殯葬服務業者"
          ]
        },
        {
          "type": "安養",
          "represented_parties": [
            "消費者",
            "安養機構"
          ]
        },
        {
          "type": "路外停車場租用",
          "represented_parties": [
            "停車位租用人",
            "停車場經營業者"
          ]
        }
      ]
    },
    "high": {
      "enabled": true,
      "review_types": [
        {
          "type": "住宅租賃",
          "represented_parties": [
            "承租人",
            "出租人"
          ]
        },
        {
          "type": "國外團體旅遊",
          "represented_parties": [
            "旅客",
            "旅行業者"
          ]
        },
        {
          "type": "搬家服務",
          "represented_parties": [
            "委託搬家服務之消費者",
            "搬家業者"
          ]
        },
        {
          "type": "經銷",
          "represented_parties": [
            "經銷商",
            "供應商"
          ]
        },
        {
          "type": "買賣",
          "represented_parties": [
            "買受人",
            "出賣人"
          ]
        },
        {
          "type": "軟體開發委託",
          "represented_parties": [
            "委託方",
            "受託開發方"
          ]
        },
        {
          "type": "合夥",
          "represented_parties": [
            "非執行業務合夥人",
            "執行業務合夥人"
          ]
        },
        {
          "type": "收購意向書",
          "represented_parties": [
            "出售股東",
            "收購方"
          ]
        },
        {
          "type": "保證",
          "represented_parties": [
            "保證人",
            "債權人"
          ]
        },
        {
          "type": "金錢借貸",
          "represented_parties": [
            "貸與人",
            "借用人"
          ]
        },
        {
          "type": "最高限額抵押",
          "represented_parties": [
            "抵押人",
            "抵押權人"
          ]
        },
        {
          "type": "會計師委任",
          "represented_parties": [
            "委任人",
            "受任人"
          ]
        },
        {
          "type": "不動產附負擔贈與",
          "represented_parties": [
            "贈與人",
            "受贈人"
          ]
        },
        {
          "type": "勞動契約",
          "represented_parties": [
            "受僱人",
            "雇主"
          ]
        },
        {
          "type": "冷鏈運送",
          "represented_parties": [
            "託運人",
            "運送人"
          ]
        },
        {
          "type": "保密協議",
          "represented_parties": [
            "接收方",
            "揭露方"
          ]
        },
        {
          "type": "不動產委託銷售",
          "represented_parties": [
            "委託人",
            "不動產經紀業者"
          ]
        },
        {
          "type": "資訊系統維運與代管服務",
          "represented_parties": [
            "服務使用方",
            "服務提供方"
          ]
        },
        {
          "type": "室內裝修工程承攬",
          "represented_parties": [
            "定作人",
            "承攬人"
          ]
        },
        {
          "type": "交通事故損害賠償和解",
          "represented_parties": [
            "受害人",
            "加害人"
          ]
        },
        {
          "type": "銷售代理・居間",
          "represented_parties": [
            "委託方",
            "代理商"
          ]
        },
        {
          "type": "設備維護保養",
          "represented_parties": [
            "設備使用方",
            "維護廠商"
          ]
        },
        {
          "type": "健身中心",
          "represented_parties": [
            "消費者",
            "健身中心業者"
          ]
        },
        {
          "type": "短期補習班",
          "represented_parties": [
            "學生",
            "短期補習班"
          ]
        },
        {
          "type": "婚紗攝影服務",
          "represented_parties": [
            "消費者",
            "婚紗攝影業者"
          ]
        },
        {
          "type": "新車買賣",
          "represented_parties": [
            "買受人",
            "出賣人"
          ]
        },
        {
          "type": "國內團體旅遊",
          "represented_parties": [
            "旅客",
            "旅行業者"
          ]
        },
        {
          "type": "殯葬服務",
          "represented_parties": [
            "消費者",
            "殯葬服務業者"
          ]
        },
        {
          "type": "安養",
          "represented_parties": [
            "消費者",
            "安養機構"
          ]
        },
        {
          "type": "路外停車場租用",
          "represented_parties": [
            "停車位租用人",
            "停車場經營業者"
          ]
        }
      ]
    }
  },
  "revise": {
    "medium": {
      "enabled": false
    },
    "large": {
      "enabled": false
    }
  },
  "compare": {
    "medium": {
      "enabled": false
    },
    "large": {
      "enabled": false
    }
  },
  "models": {
    "medium": {},
    "high": {},
    "large": {}
  },
  "capabilities": {
    "draft": {
      "enabled": true,
      "implemented": true,
      "default_model": "medium",
      "models": [
        "medium",
        "high",
        "large"
      ],
      "implemented_models": [
        "medium",
        "high",
        "large"
      ]
    },
    "review": {
      "enabled": true,
      "implemented": true,
      "default_model": "medium",
      "models": [
        "medium",
        "high",
        "large"
      ],
      "implemented_models": [
        "medium",
        "high",
        "large"
      ]
    },
    "revise": {
      "enabled": false,
      "implemented": true,
      "default_model": "medium",
      "models": [],
      "implemented_models": [
        "medium",
        "large"
      ]
    },
    "compare": {
      "enabled": false,
      "implemented": true,
      "default_model": "medium",
      "models": [],
      "implemented_models": [
        "medium",
        "large"
      ]
    }
  }
}
```

### Live description (verbatim)

```text
What this deployment offers right now, read from the service's own table (nothing is cached here).

    Read-only; creates no job and calls no model. A `model` argument is a level: medium (the default; free, local), high or large.
    Returns:
      models: the levels offered.
      capabilities: per capability (draft, review, revise, compare) whether it is enabled for you now (`enabled`), whether it is built
        (`implemented` — a capability can be built and still not open, in which case its tool answers PERMISSION_DENIED), its default
        level (`default_model`, used when `model` is omitted), `models` — the levels open to you now — and `implemented_models` — the
        levels built; a level listed only in implemented_models is refused with PERMISSION_DENIED.
      draft / review / revise / compare: per implemented level, `{"enabled": true|false}`. Every draft level drafts any contract or
        document, for either party or neutral, under any of draft.jurisdictions.
      draft also: accepted jurisdictions, represented_party values and languages (draft_contract language; omitted = the jurisdiction's own). review also: `review_types` — the types with their own review, each with its
        two parties (`represented_parties`) and a one-sentence `description` (the contracts it fits and how it differs from
        similar types), for review_contract review_type; every level reviews any other contract too.
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {},
  "title": "get_capabilitiesArguments",
  "type": "object"
}
```

---

## `apply_supplement`

Added 2026-12-07. When a review is completed and `get_job` shows `supplement: "attached"`, `apply_supplement(job_id, items?, revision_author?)` puts that review's supplemental findings into the revised contract. Send all of them (omit `items`) or only some: `items` is a list of the supplemental items' numbers — the numbers that follow the important issues in `review_comments` and `findings`. The call creates a **new review job** (its own `job_id`); poll it with `get_job` and download with `get_artifact` as any review. Its `revised_docx`, `clean_docx` and `redline` carry the changes the chosen supplemental items bring, as tracked changes together with the original review's; its `review_comments` no longer mark the applied items as not in the revision. The original review's files are unchanged. The new job runs at the original review's level and is settled on its own (`high` / `large` are charged by usage, and need a positive prepaid balance as any charged job). Applying again always starts from the original review's revision plus the items chosen that time. Refusals, before any job is created: a review that is not the caller's, not completed, or without attached supplemental findings — `INVALID_INPUT` (`detail: "no_supplement_to_apply"`, with its `supplement`); a review completed before this tool existed — refused by the service (re-run the review); an `items` number that is not one of its supplemental items — `INVALID_INPUT`.

## `get_job`

### Purpose

Retrieve the current public state of a previously submitted AurCounsel job.

### Public status vocabulary

```text
submitted
processing
completed
failed
unknown
```

### Terminal semantics

- `completed` — terminal success. Completed deliverables may be retrieved according to the artifact contract.
- `failed` — terminal failure. Do not retry artifact retrieval on the assumption that the job is merely unfinished.
- `unknown` — the server received a state from the engine that it does not map. The raw engine value is carried in `upstream_status`. It is **not** the response for an unrecognised job identifier; that case is a `JOB_NOT_FOUND` application error (see [errors.md](errors.md)).

### Live description (verbatim)

```text
Get the state of any job submitted through this server.

    capability says which kind of job this is: review, draft, compare or
    revise. It is null only for a job row the service could not classify, and
    the reply then also carries artifacts_blocked saying so.

    status is one of submitted, processing, completed, failed, or unknown.
    'unknown' means LegalOS reported a state this server does not map; the raw
    value is in upstream_status. A job that ran and failed comes back as
    'failed' with a failure block — LegalOS reports that in the body rather than
    as an HTTP error, so check the status and not just the call. failure.error_code
    is INPUT_TOO_LONG for a compare whose two documents together are longer than
    the level reads at once (input_tokens, limit_tokens, and fits_levels: other
    levels known to hold them, empty when none is known), DRAFT_UNFINISHED for a
    draft that stopped mid-sentence (submit again), and JOB_FAILED otherwise.

    revision is present only on a revise job, and it is where a revision's
    result lives: outcome is applied, blocked or needs_clarification, with
    reason for the two that are not applied. A revision that delivered nothing
    still completes — status alone does not say which of the three happened, so
    read this block before asking for the document.

    draft is present on a finished draft: outcome is drafted (the contract),
    declined (not drafted — the request should not be, e.g. an unlawful
    transaction; draft_summary has the reasons) or needs_input (not drafted —
    the request lacks or contradicts what the contract needs; questions lists
    what to ask the user, then submit again with the answers). Only drafted
    has draft_html / draft_docx. declined and needs_input are completed, not
    failed.

    note_check is present on a finished draft: {checked, corrected, removed}
    counts the statute article citations in the draft's notes — each one was
    read against the statute text; a wrong number is corrected, one that cannot
    be confirmed is removed (the law name stays). Null for other jobs and for
    drafts from before the check existed.

    citations is present on a completed review or draft: the counts of its
    citation check (get_artifact citations) — {complete, statutes: {found,
    no_such_article, unknown_law, deleted, not_checked}, quotes: {matches,
    differs, none}, judgments: {found, not_in_source, multiple, not_checked},
    unparsed}. complete false: a lookup did not answer, the review or draft
    itself is complete. Null for other jobs and for jobs from before the check.

    artifacts lists what this job produces, each with a ready flag. If
    artifacts is empty there will be an artifacts_blocked block naming why no
    address could be built; an empty list on its own is never the answer.

    progress (fast_legal) is the step the job is on now: step and a short
    Chinese text. To follow a fast_legal job as it runs, pass after_seq (0 on
    the first poll, then the last_seq of the previous reply): the reply adds
    events, only those after that number, and last_seq. Events are progress
    steps, text (the next piece of the answer while it is being written; join
    them in order) and a final done. The joined text is a draft: when status
    is completed, answer_markdown is the answer and replaces it, and
    draft_check.class says how they differ (A same, B citation / format
    clean-up only, C rewritten by the evidence review: tell the reader the
    shown text was replaced). A failed job's draft is not an answer. Polling
    again with the same after_seq is safe and repeats nothing earlier.

    review, draft, revise and compare follow the same way (bus 9462): pass
    after_seq and the reply adds events after it and last_seq. Each event is
    {seq, ts, type, step, text, detail?}: type progress is a step the job
    reached — step a fixed English code, text a short Chinese line, detail what
    it is on (a count, or the clause number and title it is on, e.g.
    第 12／40 條:第五條 違約金) — and the last is type done (status completed or
    failed). progress.text is the step the job is on now, in Chinese, with or
    without after_seq.

    sources (fast_legal, completed) lists the statutes and judgments the
    answer cites, each with retrieval saying what this run actually obtained
    of it (text / excerpt / listed for a statute; read / excerpt / listed for
    a judgment; cited_in_retrieved_judgment; not_retrieved, with no content).
    Content is only what was retrieved; a statute text that was cut short has
    text_truncated true. sources_summary counts them, and the retrieved results
    the answer does not cite. A source being listed does not mean the answer's
    legal analysis of it is correct. Jobs from before sources existed have
    null. Each judgment also has doc_id (the one this run obtained; null when
    not retrieved, and for jobs before doc_id existed) and case_category
    (民事 / 刑事 / 行政 from that doc_id, else null): read_judgment by doc_id
    opens that same judgment.

    supplement is present on a completed review: its supplemental findings, a
    second check that may still run after the review is completed. pending —
    still being checked, the memo and review comments you download now do not
    have them yet; attached — the memo and review comments include them
    (download them again if you fetched them while it was pending); none —
    nothing to add; failed — the supplemental check did not finish and the
    delivered review stands as it is. Poll get_job until it is no longer
    pending to know. Null for other jobs, while a review is running, and for
    reviews from before this field.

    cost / cost_status: cost is the amount the job is settled at,
    {amount_micros, currency, final}, present when cost_status is settled —
    fixed when the job ends (a review: once its supplement is no longer
    pending, until then not_final); a failed job, including one interrupted by a
    service restart, is settled at 0. not_final: the job has not ended.
    unsupported: this capability / model has no settlement (currently
    draft_contract and fast_legal at levels high and large are settled;
    medium is not).

    Args:
        job_id: The handle returned when the job was submitted.
        after_seq: Return the job's events after this sequence number (0 on the first poll, then the previous last_seq).
    
```

Server-emitted strings are reproduced unchanged here. The live `capability` vocabulary also carries `revise`; the response field table below is the one to read for it. `after_seq` and the fields it adds are described in [Following a `fast_legal` job as it runs](#following-a-fast_legal-job-as-it-runs-after_seq).

### Exact input schema (verbatim)

```json
{
  "properties": {
    "job_id": {
      "title": "Job Id",
      "type": "string"
    },
    "after_seq": {
      "anyOf": [
        {
          "type": "integer"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "After Seq"
    }
  },
  "required": [
    "job_id"
  ],
  "title": "get_jobArguments",
  "type": "object"
}
```

### Exact response shape

The tool returns `isError: false` and a single text content block containing this JSON object:

| Field | Type | Meaning |
|---|---|---|
| `ok` | boolean | `true` on a resolved job; `false` on an application error (see [errors.md](errors.md)). |
| `job_id` | string | Echo of the requested identifier. A `job_id` is an opaque string: store and send it back exactly as received, and do not parse it or assume a length or character set (it may contain characters such as `~`). |
| `capability` | string \| null | `review`, `draft`, `compare`, or `revise`. `null` only for an unclassifiable job row, in which case `artifacts_blocked` explains. |
| `status` | string | Canonical status. One of the five values above. |
| `status_recognised` | boolean | `false` when the engine's status did not map — which is what produces `status: "unknown"`. |
| `upstream_status` | string | The raw engine value behind `status`. Observed: `"done"` for `completed`, `"error"` for `failed`. |
| `progress.fraction` | number | 0.0–1.0. |
| `progress.stage` | string | Engine stage name. Observed: `"done"`, `"identifying"`. |
| `progress.stage_recognised` | boolean | Whether the stage name mapped. |
| `summary.line` | string \| null | Human-readable one-line summary; `null` on a failed job and on a finished draft (read `draft_summary`). |
| `summary.clauses` | integer \| null | Review only. |
| `summary.replaced` | integer \| null | Review only. |
| `summary.have_revised` | integer \| null | Review only. |
| `summary.not_applied` | integer \| null | Review only. |
| `summary.states_status` | string \| null | Observed: `"ok"`. |
| `revision` | object \| null | Revision jobs. The block below — this, not `status`, is where a revision's result is reported. |
| `revision.outcome` | string | What the revision did. Observed: `"applied"`. The server's recognised set holds three values; the other two are `needs_clarification`, for an instruction that could not be tied to a clause, and `blocked`. |
| `revision.outcome_recognised` | boolean | `false` when the engine's outcome did not map, as `status_recognised` is for `status`. |
| `revision.replaced` | integer | How many clauses were replaced. Observed: `1`, for a one-clause instruction. |
| `revision.not_applied` | integer | How many requested changes were not applied. Observed: `0`. |
| `revision.reason` | string \| null | Why the revision was not applied; `null` when it was. |
| `note_check` | object \| null | Finished drafts. `{checked, corrected, removed}`: how many statute article citations in `draft_summary` were checked against the article text, how many were changed to the article that says what the sentence says, and how many article numbers were removed because they could not be confirmed (the law name stays). `null` for other capabilities and for drafts from before the check existed. |
| `artifacts` | array | See below. Never empty without `artifacts_blocked`. |
| `artifacts_blocked` | object \| null | Present when no artifact address could be built. Observed `null` in both captures. |
| `failure` | object \| null | Present when `status` is `failed`: `error_code` `INPUT_TOO_LONG` (with `input_tokens`, `limit_tokens`, `fits_levels`), `DRAFT_UNFINISHED` or `JOB_FAILED`. See [Failure representation](#failure-representation). |

Each `artifacts[]` entry:

| Field | Type | Notes |
|---|---|---|
| `name` | string | Artifact name; this is the value to pass to `get_artifact` as `artifact`. |
| `url` | string | `https://mcp.clawplus.pro/artifact/<job_id>/<name>` |
| `media_type` | string | Observed: `text/html`, `text/markdown`, and the OOXML wordprocessing type. |
| `inline_text_available` | boolean | `false` for binary artifacts. |
| `ready` | boolean | Whether this artifact has been written. |

### Following a `fast_legal` job as it runs (`after_seq`)

`review`, `draft`, `revise` and `compare` jobs take `after_seq` too (since 2026-10-21): their events are work steps (`progress`) and a final `done` — no answer text. Each capability's steps are listed in [job-lifecycle.md](job-lifecycle.md#stage-lists-all-capabilities).

`get_job` takes an optional integer `after_seq`. Without it the reply is the one described above, so a client that only reads the finished result needs no change. With it — on a `fast_legal` job; other capabilities ignore it — the reply also carries:

| Field | Type | Meaning |
|---|---|---|
| `events` | array | The job's events whose `seq` is greater than `after_seq`, in order. |
| `last_seq` | integer | The highest `seq` known for the job. Send it as `after_seq` on the next poll. It is never lower than the `after_seq` you sent. |

A negative `after_seq` is refused with `INVALID_INPUT`, `context.field: "after_seq"`.

Every event has `seq` (an integer starting at 1 and strictly increasing within the job), `ts` (Unix time, seconds) and `type`:

| `type` | Further fields | Meaning |
|---|---|---|
| `progress` | `step`, `text` | The job moved on. `step` is `accepted`, `retrieval`, `answer`, `review` or `revise`; `text` is a short Chinese description, such as 「正在檢索法律資料…」 or a search label with its result count. |
| `text` | `text` | The next piece of the answer while it is being written. Join the `text` events in `seq` order. They are sent in batches of about half a second. |
| `done` | `status`, `text`, and `draft_check` (completed) or `run_event` (failed) | The job ended. It is always the last event. |

Events carry no model reasoning and no raw tool output: a search is reported as a label and a count.

While the job is `processing`, the top-level `progress` is the latest `progress` event as `{"step": ..., "text": ...}`, with or without `after_seq`. It is `null` once the job is terminal.

A `processing` reply with events:

```json
{
  "ok": true,
  "job_id": "0123456789abcdef",
  "capability": "fast_legal",
  "status": "processing",
  "progress": {"step": "answer", "text": "正在撰寫回答…"},
  "answer_markdown": null,
  "evidence": null,
  "draft_check": null,
  "artifacts": [{"name": "fast_answer", "ready": false}],
  "events": [
    {"seq": 21, "ts": 1792258110.52, "type": "progress", "step": "answer", "text": "正在撰寫回答…"},
    {"seq": 22, "ts": 1792258111.07, "type": "text", "text": "..."}
  ],
  "last_seq": 22
}
```

#### Draft and final answer

The text joined from `text` events is a **draft**, written before the evidence review has finished. When `status` is `completed`, `answer_markdown` is the answer: show it in place of the draft. Nothing is sent after `done`, so a later poll cannot overwrite the answer with draft text.

`draft_check` (on a completed job, with or without `after_seq`; `null` otherwise) says how the answer differs from the draft:

| `draft_check.class` | Meaning | What to show |
|---|---|---|
| `A` | Identical. | The answer. |
| `B` | Only citation or format clean-up, for example an unverified judgment number omitted or a quotation marked as a paraphrase. `changes` counts them. | The answer. |
| `C` | Rewritten by the evidence review. | The answer, and tell the reader that the text shown earlier was replaced. |

When `status` is `failed`, the draft is **not** an answer and must not be presented as a completed legal answer. `answer_markdown` and `evidence` are `null`.

#### Polling and reconnecting

```python
seq, draft = 0, ""
while True:
    job = get_job(job_id, after_seq=seq)        # one tools/call
    for event in job["events"]:
        if event["type"] == "progress":
            show_progress(event["text"])
        elif event["type"] == "text":
            draft += event["text"]
            show_draft(draft)
    seq = job["last_seq"]
    if job["status"] == "completed":
        show_answer(job["answer_markdown"], job["sources"], job["draft_check"])
        break
    if job["status"] == "failed":
        show_failure()                            # the draft is not an answer
        break
    time.sleep(2)
```

- Events belong to the `job_id` you poll, and `seq` counts within that job only. Keep one event list per job. When a new question starts a new job, start a new list at `after_seq` 0, and do not show an earlier job's progress or text under the new question.
- Polling again with the same `after_seq` is safe: it returns the same events and nothing earlier. If you merge replies, de-duplicate by `seq`.
- After a dropped connection or a restart of your client, continue with the last `last_seq` you processed. Events are kept by the service, so nothing is lost or repeated.
- Polling every 2 seconds worked in testing. The rate limit (120 requests per 60 seconds per client IP) is shared by every client behind one IP.
- Stop polling when `status` is `completed` or `failed`.

For scale, one production job on 2026-10-17, polled every 2 seconds, received its first `text` event about 21 seconds after submission and was `completed` at about 74 seconds, after 37 polls and about 46 KB of responses in total. That is a single data point, not a service level.

#### Retention

Events are kept for **1 hour after the job ends**. They are removed by a sweep that runs about every 15 minutes, so they can remain for up to about 75 minutes. After that, a poll with `after_seq` returns `events: []` and `last_seq` equal to the `after_seq` you sent. `status`, `answer_markdown`, `evidence` and `draft_check` are unchanged, and the answer itself is not removed.

There is no cancel operation, and no list of sources is returned.

### Cost (`cost`, `cost_status`)

Every `get_job` reply carries `cost_status`, and `cost` when it is settled:

| `cost_status` | `cost` | Meaning |
|---|---|---|
| `settled` | `{"amount_micros": <int>, "currency": "USD", "final": true}` | The amount this job is settled at. Fixed when the job ends: the first `completed` / `failed` reply already carries it, and every later read returns the same value. |
| `not_final` | `null` | The job has not ended yet. |
| `unsupported` | `null` | This capability or model has no settlement. Keep your own accounting for it. |

`amount_micros` is US dollars × 1,000,000 (an integer).

**What the amount is.** The amount the job is settled at, fixed when the job ends.

**Failed jobs are not charged:** a job that ends `failed` — including a draft cut short, stopped early or refused because the model was unavailable, and a job interrupted by a service restart — is settled at `amount_micros: 0`.

**Support matrix** (as deployed on 2026-10-20):

| Capability | Level | `cost_status` when finished |
|---|---|---|
| `draft_contract` | `high`, `large` | `settled` |
| `draft_contract` | omitted / `medium` | `unsupported` |
| `review_contract` | omitted / `medium` | `unsupported` |
| `compare_contracts`, `revise_contract` | — | not open (`PERMISSION_DENIED`) |
| `fast_legal` | `level: "high"` / `"large"` | `settled` (see [Levels and cost](#levels-and-cost-level-cost-cost_status)) |
| `fast_legal` | `level` omitted / `"medium"` | `unsupported` |


### Canonical status field

`status`, at the top level of the response body. Not `upstream_status`, and not `progress.stage`.

### Status values: what was and was not observed

| Value | Observed live? | Basis |
|---|---|---|
| `completed` | yes | Two completed review jobs, one of them polled from submission through to completion. |
| `failed` | yes | A terminally failed review job. |
| `processing` | yes | Nine consecutive `get_job` reads on the job submitted during this pass. |
| `submitted` | **only in the submission response** | The `review_contract` response reported `status: "submitted"` for the new job. No `get_job` call returned `submitted`: the first poll, 16 seconds after submission, already read `processing`. Whether `get_job` ever reports `submitted` — and for how long — was not established. |
| `unknown` | **UNRESOLVED** | Declared by the live tool description. It requires the engine to emit an unmapped state, which cannot be induced from the public interface. |

`unknown` is a **normal `get_job` result value** — not a tool error, and not a request-validation outcome. That is stated by the live tool description; the behavior itself was not observed.

### Verified examples

**Completed job** — request:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call",
 "params":{"name":"get_job","arguments":{"job_id":"<JOB_ID>"}}}
```

Response body — the tenth and final read on the synthetic contract submitted during this pass. Job identifiers are replaced with the placeholder `<JOB_ID>`; every other value is verbatim:

```json
{
  "ok": true,
  "job_id": "<JOB_ID>",
  "capability": "review",
  "status": "completed",
  "status_recognised": true,
  "upstream_status": "done",
  "progress": {
    "fraction": 1.0,
    "stage": "done",
    "stage_recognised": true
  },
  "summary": {
    "line": "審閱完成 — 8/8 條款已套用修訂",
    "clauses": 8,
    "replaced": 8,
    "have_revised": 8,
    "not_applied": 0,
    "states_status": "ok"
  },
  "artifacts": [
    {
      "name": "redline",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/redline",
      "media_type": "text/html",
      "inline_text_available": true,
      "ready": true
    },
    {
      "name": "original",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/original",
      "media_type": "text/html",
      "inline_text_available": true,
      "ready": true
    },
    {
      "name": "revised",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/revised",
      "media_type": "text/html",
      "inline_text_available": true,
      "ready": true
    },
    {
      "name": "revised_docx",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/revised_docx",
      "media_type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
      "inline_text_available": false,
      "ready": true
    },
    {
      "name": "memo",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/memo",
      "media_type": "text/html",
      "inline_text_available": true,
      "ready": true
    },
    {
      "name": "review_comments",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/review_comments",
      "media_type": "text/markdown",
      "inline_text_available": true,
      "ready": true
    }
  ],
  "artifacts_blocked": null,
  "failure": null
}
```

`summary` is capability-specific; the fields above are the review shape. `completed` does not imply that every requested change landed — a second, pre-existing completed review job read during this work reported `not_applied: 1` while still returning `status: "completed"` and `states_status: "ok"`. Read `summary`, not just `status`.

**Job in progress** — same request shape. This is the first of nine `processing` reads on the job submitted during this pass, taken 16 seconds after submission:

```json
{
  "ok": true,
  "job_id": "<JOB_ID>",
  "capability": "review",
  "status": "processing",
  "status_recognised": true,
  "upstream_status": "running",
  "progress": {
    "fraction": 0.26,
    "stage": "comparing",
    "stage_recognised": true
  },
  "summary": {
    "line": null,
    "clauses": null,
    "replaced": null,
    "have_revised": null,
    "not_applied": null,
    "states_status": null
  },
  "artifacts": [
    {
      "name": "redline",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/redline",
      "media_type": "text/html",
      "inline_text_available": true,
      "ready": false
    },
    {
      "name": "original",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/original",
      "media_type": "text/html",
      "inline_text_available": true,
      "ready": false
    },
    {
      "name": "revised",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/revised",
      "media_type": "text/html",
      "inline_text_available": true,
      "ready": false
    },
    {
      "name": "revised_docx",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/revised_docx",
      "media_type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
      "inline_text_available": false,
      "ready": false
    },
    {
      "name": "memo",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/memo",
      "media_type": "text/html",
      "inline_text_available": true,
      "ready": false
    },
    {
      "name": "review_comments",
      "url": "https://mcp.clawplus.pro/artifact/<JOB_ID>/review_comments",
      "media_type": "text/markdown",
      "inline_text_available": true,
      "ready": false
    }
  ],
  "artifacts_blocked": null,
  "failure": null
}
```

Three things to read off this body, all of which matter to a client:

- The full `artifacts` array is present while the job is still running, with the same six names, the same URLs, and the same media types as at completion. Only `ready` differs. **The presence of an artifact entry is not a signal that the artifact exists.** Branch on `ready`, and on terminal `status`.
- Every `summary` field is `null` until the job finishes.
- `upstream_status` was `running` while public `status` was `processing`, and `status_recognised` was `true` — the mapping was in place, not a fallback.

**Terminally failed job** — same request shape, different identifier:

```json
{
  "ok": true,
  "job_id": "<FAILED_JOB_ID>",
  "capability": "review",
  "status": "failed",
  "status_recognised": true,
  "upstream_status": "error",
  "progress": { "fraction": 0.15, "stage": "identifying", "stage_recognised": true },
  "summary": {
    "line": null, "clauses": null, "replaced": null,
    "have_revised": null, "not_applied": null, "states_status": null
  },
  "artifacts": [
    { "name": "redline",         "url": "https://mcp.clawplus.pro/artifact/<FAILED_JOB_ID>/redline",         "media_type": "text/html",     "inline_text_available": true,  "ready": false },
    { "name": "original",        "url": "https://mcp.clawplus.pro/artifact/<FAILED_JOB_ID>/original",        "media_type": "text/html",     "inline_text_available": true,  "ready": false },
    { "name": "revised",         "url": "https://mcp.clawplus.pro/artifact/<FAILED_JOB_ID>/revised",         "media_type": "text/html",     "inline_text_available": true,  "ready": false },
    { "name": "revised_docx",    "url": "https://mcp.clawplus.pro/artifact/<FAILED_JOB_ID>/revised_docx",    "media_type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document", "inline_text_available": false, "ready": false },
    { "name": "memo",            "url": "https://mcp.clawplus.pro/artifact/<FAILED_JOB_ID>/memo",            "media_type": "text/html",     "inline_text_available": true,  "ready": false },
    { "name": "review_comments", "url": "https://mcp.clawplus.pro/artifact/<FAILED_JOB_ID>/review_comments", "media_type": "text/markdown", "inline_text_available": true,  "ready": false }
  ],
  "artifacts_blocked": null,
  "failure": { "error_code": "JOB_FAILED" }
}
```

Note the shape of terminal failure: `ok` is still `true` — the *call* succeeded — `progress.fraction` is frozen wherever it stopped, every `artifacts[].ready` is `false`, and `failure.error_code` is set. A client that checks only `ok` will misread this job as healthy.

### Failure representation

`failure` is an object with `error_code`. Two fixed causes have their own code: `INPUT_TOO_LONG` — a compare whose two documents together are longer than the level reads at once, failed before any model was called; it also carries `input_tokens` (their length), `limit_tokens` (the most this level reads) and `fits_levels` (other levels known to hold them; empty when none is known) — and `DRAFT_UNFINISHED` — a draft that stopped mid-sentence, not delivered; submit again. Every other failure is `JOB_FAILED`, with no further field: its reason is not available through this interface.

```json
"failure": {"error_code": "INPUT_TOO_LONG", "input_tokens": 119304, "limit_tokens": 49536, "fits_levels": []}
"failure": {"error_code": "DRAFT_UNFINISHED"}
```

### Retry / poll hints

**UNRESOLVED.** The live responses carry no `retry_after`, no polling interval, and no rate-limit fields. The server `instructions` and the tool descriptions say to poll until the status is `completed` or `failed`, without naming an interval. No rate limiting was encountered during this capture; that is not evidence that none exists.

One job was polled at a fixed 15-second interval and reached `completed` after ten reads. That interval was chosen by the caller, not recommended by the server, and one job is not a service-level characteristic. See [job-lifecycle.md](job-lifecycle.md) for the sequence.

---

## `get_artifact`

### Purpose

Retrieve a completed deliverable generated by AurCounsel.

### Public guarantees

- Artifact retrieval is for deliverables exposed by the public artifact contract.
- Artifact availability must not be interpreted independently of terminal job state.
- A failed job's partial/generated internal output is not a completed deliverable.

**`findings` (review).** JSON: `version` (2), `ocr_sourced` (the contract was read from a scan, as the opinion says), `lead` (any text before the first issue), `items` and `clauses`. `lead` followed by every item's `text`, in order, is the opinion's 重要議題 section exactly. Each item: `number` (as on the page), `text`, `clauses` (each contract clause the item names: `ref` as written, e.g. 第四條第1項, `clause`, `paragraph`, `found`), `statutes` (each article cited: `law`, `law_known`, `article`, `article_key`, `ref` — open one with `get_article`) and `judgments` (each case cited: `court`, `case_number`, `case_category`, `ref` — open one with `read_judgment(court, case_number, case_category)`). `court` is the court written right before the case number, named as `read_judgment` takes it (the Judicial Yuan's list of courts; 台 and 臺 alike; a former name such as 智慧財產法院 gives today's court); a 釋字 is 司法院's and a 憲判字 憲法法庭's. When the text names no court, or only a shortening that could mean more than one (高院, 地院), `court` is `null` — it is never guessed from the case number. `case_number` is the number as `read_judgment` takes it; `case_category` is 民事, 刑事 or 行政 when the text writes it right after the number (…號民事判決, …號刑事裁定), else `null` — it is not assumed from the contract (pass it to `read_judgment` when it is not `null`: the same number can be both a 民事 and a 刑事 case); `ref` is the citation as written, court included, whitespace dropped. `clauses` (top level) holds each clause found once, keyed by its number: `original_text`, `para_start` / `para_end` (paragraph positions in the original), `changed` (whether the revised contract changed it; `null` when that cannot be told) and `revised_text` when it did; a clause only the revised contract has is one the revision added (`original_text` null). Example item (made-up text):

```json
{"number": 2, "text": "### 2. 違約金過高(第四條)\n依民法第252條得酌減;參照最高法院112年度台上字第123號、111年度上字第9號及釋字第748號。\n\n",
 "clauses": [{"ref": "第四條", "clause": 4, "paragraph": null, "found": true}],
 "statutes": [{"law": "民法", "law_known": true, "article": "第252條", "article_key": "252", "ref": "民法第252條"}],
 "judgments": [{"court": "最高法院", "case_number": "112年度台上字第123號", "case_category": null, "ref": "最高法院112年度台上字第123號"},
               {"court": null, "case_number": "111年度上字第9號", "case_category": null, "ref": "111年度上字第9號"},
               {"court": "司法院", "case_number": "釋字第748號", "case_category": null, "ref": "釋字第748號"}]}
```

A review that has no findings — completed before findings existed, or completed without them — lists `findings` with `ready: false` in `get_job` even though the job is `completed`, and `get_artifact(job_id, "findings")` answers `ok: false`, `error_code: "NOT_FOUND"`, `context: {"detail": "review_has_no_findings", "artifact": "findings"}` (the download URL answers HTTP 404). That answer is final: do not retry; the same opinion is in `review_comments`.

### Live description (verbatim)

```text
Read one artifact of a finished job.

    Text artifacts are returned as text. A .docx artifact is returned as a URL
    only: it is a binary deliverable meant to be downloaded, not carried through
    a JSON payload.

    Which artifact names are valid depends on what kind of job this is — call
    get_job first and read artifacts[].name. Artifacts do not all appear at
    once, so also read artifacts[].ready. Asking early is not an error: the
    reply says available: false.

    Args:
        job_id: The handle returned when the job was submitted.
        artifact: A public artifact name for this job's capability.
            A review offers redline (revised_docx shown as one page with its
            tracked changes: this review's and any already in the upload,
            told apart and each with its author and date), original (the
            uploaded contract; when it carries tracked changes they are shown,
            and the review read its text with them accepted), revised,
            revised_docx (the revised contract to deliver, always with tracked
            changes: any tracked changes already in the upload are kept, and
            this review's changes are tracked changes by revision_author or
            AurCounsel), clean_docx (revised_docx with every tracked change
            accepted, no revision marks; a review completed before it existed
            lists it as not ready and asking answers NOT_FOUND, detail
            review_has_no_clean_docx — final, do not retry), memo (the opinion document), review_comments (the review opinion
            the LegalOS UI shows the lawyer) and findings (the same opinion's
            important issues as a JSON list of items, each with the contract
            clauses, statutes and judgments it cites). A review without findings
            lists findings as not ready, and asking for it answers NOT_FOUND
            (detail review_has_no_findings) — final, do not retry.
            A draft offers draft_html (the drafted contract), draft_docx (the
            same contract to deliver) and draft_summary (the notes for the
            client; for a draft that is not a contract, the reasons or the
            questions). A draft
            whose get_job draft.outcome is not drafted lists draft_html and
            draft_docx as not ready, and asking for them answers NOT_FOUND
            (detail draft_not_drafted) — final, do not retry.
            A review and a draft also offer citations: the citation check of
            what they delivered (the review's memo and revised contract; the
            drafted contract), the same answer check_citations gives. A job
            completed before the check lists citations as not ready, and
            asking for it answers NOT_FOUND (detail job_has_no_citations) —
            final, do not retry.
            A compare offers compare_redline (what changed between the two
            versions), compare_memo and compare_synthesis.
            A revision offers revised_docx (the revised contract to deliver)
            and redline_docx (the same revision as tracked changes). Both exist
            only for an applied revision — read revision.outcome from get_job.
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "job_id": {
      "title": "Job Id",
      "type": "string"
    },
    "artifact": {
      "title": "Artifact",
      "type": "string"
    }
  },
  "required": [
    "job_id",
    "artifact"
  ],
  "title": "get_artifactArguments",
  "type": "object"
}
```

The parameter is named `artifact`, not `artifact_type`. Both fields are required. The schema declares `artifact` as a plain string with no enum; the accepted vocabulary is enforced at call time and returned in the error body.

### Artifact vocabulary, response shape, and failure behavior

See [artifacts.md](artifacts.md), which carries the artifact vocabulary by capability, the response field table, and the observed responses for the available, binary, unavailable, and unknown-job cases.

---

### `draft_summary` format

`draft_summary` is Markdown addressed to the client, in four sections, always in this order and always with these four heading lines, each a line of its own written exactly so (bold, no `#`):

```text
**起草重點**
**建議的商業條件**
**仍需您決定的事項**
**主要風險與注意事項**
```

Under each heading, every point is one line starting with `*   ` (an asterisk and three spaces), with a blank line between points. Under **建議的商業條件**, each point names the article, the matter and the suggested value or arrangement, gives the reason for the suggestion, and ends with 「此為建議商業條件，可依您的需要調整。」; a section with nothing to list has the single point `*   無`. A 書狀 may end with a further bold **法律依據** block listing the statutes retrieved for it. A change to this format is recorded in the CHANGELOG before it is deployed.

## Uploading a document (`/upload`)

`file_ref` / `file_a_ref` / `file_b_ref` are handles to a document uploaded beforehand. Uploading is a plain HTTP request to the same host, not an MCP tool call, and carries the same `Authorization: Bearer <AURCOUNSEL_MCP_TOKEN>` header.

```bash
curl https://mcp.clawplus.pro/upload \
  -H "Authorization: Bearer $AURCOUNSEL_MCP_TOKEN" \
  --data-binary @contract.docx
```

- The body is the document's raw bytes — not multipart, not JSON, not base64. The `Content-Type` is not read; the file type is identified from content. No file name, query string or path segment is accepted; the name stays a tool argument (`file_name`).
- Success is HTTP 200 with a JSON body:

  ```json
  {"ok": true, "file_ref": "<FILE_REF>", "size": 123456, "sha256": "<SHA256>",
   "detected_kind": "docx", "integrity_status": "<STATUS>", "expires_at": "2026-01-01T00:00:00Z"}
  ```

- A `file_ref` is valid for **one hour** (`expires_at`), can be used only by the identity that uploaded it, and can be revoked early with `DELETE /upload` carrying the handle in the `x-legalos-file-ref` header (never in the URL). A ref that has expired, been revoked, or belongs to another identity is refused with `FILE_REF_NOT_USABLE`; upload the document again.
- The same document checks apply as for base64: at most **50 MB**; `.docx`, `.pdf` or `.doc` (compare accepts `.docx` only). Refusals carry the application error body with an HTTP status: `400` (`INVALID_INPUT`, `EMPTY_FILE`, `INVALID_FILE_PAYLOAD`), `413` (`FILE_TOO_LARGE`), `415` (`UNSUPPORTED_FILE_TYPE`); any method other than `POST` / `DELETE` is `405`.

## Schema synchronization checklist

Before a release of this repository, compare all documented tools against one fresh live discovery capture. Verify:

- exact tool names;
- exact descriptions;
- required vs optional fields;
- JSON types;
- enums;
- defaults, if publicly declared;
- response shapes;
- public error responses;
- any newly added or removed tools.

## `fast_legal`

### Purpose

Answer a legal question with bounded research and report whether the evidence found was sufficient. Fast Legal performs bounded legal research using AurCounsel's legal retrieval capabilities. `level`: `medium` (the default) is free and the fastest; `high` is charged by usage; `large` is charged by usage and researches the most deeply. A level that is not open now (`get_capabilities` `capabilities.fast_legal.models`) is refused with `PERMISSION_DENIED` before anything is sent; while `medium` is not open, an omitted `level` is refused the same way (see [`get_capabilities`](#get_capabilities)).

### Live description (verbatim)

```text
Answer a legal question with bounded research, and say whether the evidence found was sufficient.

    Fast Legal performs bounded legal research using AurCounsel's legal retrieval capabilities (statutes and court
    judgments) and returns an answer together with an evidence-sufficiency status:
    COMPLETE — the evidence found supports the core answer (it does not mean research was exhaustive);
    INSUFFICIENT_EVIDENCE — only part of the answer could be supported; evidence.insufficiency_reason says what and why.
    The status is model-assessed, not a guarantee. A run usually takes one to a few minutes.

    Returns immediately with a job_id. Poll get_job with that job_id; when status is completed the answer is in
    answer_markdown and the status in evidence (also available as get_artifact(job_id, "fast_answer")). When it is
    failed, failure.error_code says why: RETRIEVAL_FAILED — no statute or judgment could be retrieved (tried twice), so
    no answer was written; FAST_UNAVAILABLE — the run did not complete.

    Levels: medium (the default) is free and the fastest; high is charged by usage; large is charged by usage and
    researches the most deeply. For high and large, once the job is completed or failed, get_job returns cost
    {amount_micros, currency, final} with cost_status settled (a failed job is settled at 0). answer_markdown is the
    answer alone; read the charge from cost.

    Args:
        question: The legal question, in the user's own words.
        level: medium (default), high or large.
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "question": {
      "title": "Question",
      "type": "string"
    },
    "level": {
      "default": "medium",
      "enum": [
        "medium",
        "high",
        "large"
      ],
      "title": "Level",
      "type": "string"
    }
  },
  "required": [
    "question"
  ],
  "title": "fast_legalArguments",
  "type": "object"
}
```

### Parameters

| Parameter | Type | Required | Meaning |
| --- | --- | --- | --- |
| `question` | string | yes | The legal question, in the user's own words. Empty → `INVALID_INPUT` with `context: {"field": "question"}`. |
| `level` | string | no | `medium` (default): free, the fastest. `high`: charged by usage. `large`: charged by usage, the deepest research. Any other value → `INVALID_INPUT` with `context: {"field": "level"}`. |

### Lifecycle and result

The call returns immediately with `{"ok": true, "job_id": "...", "capability": "fast_legal", "status": "submitted"}`. Poll `get_job`: `status` moves from `processing` to `completed` (or `failed`); to follow the job while it runs, see [`after_seq`](#following-a-fast_legal-job-as-it-runs-after_seq). When `completed`, `answer_markdown` carries the answer as Markdown, `draft_check` says how it differs from the draft shown while it was written, `sources` lists what it cites (see [Sources](#sources-sources-sources_summary)), `evidence` carries the evidence-sufficiency status, and `artifacts` lists one artifact, `fast_answer`, which `get_artifact` returns as `text/markdown` together with the same `evidence`. Every reply also carries `level`, `cost` and `cost_status` (see [Levels and cost](#levels-and-cost-level-cost-cost_status)).

```json
{
  "ok": true,
  "job_id": "0123456789abcdef",
  "capability": "fast_legal",
  "status": "completed",
  "progress": null,
  "answer_markdown": "...",
  "evidence": {
    "status": "COMPLETE",
    "insufficiency_reason": "",
    "review_outcome": "PASS"
  },
  "draft_check": {"class": "A", "changes": 0},
  "sources": [ ... ],
  "sources_summary": { ... },
  "artifacts": [{"name": "fast_answer", "ready": true}],
  "level": "medium",
  "cost": null,
  "cost_status": "unsupported"
}
```

| `evidence` field | Meaning |
| --- | --- |
| `status` | `COMPLETE` — the evidence found supports the core answer (it does not mean the research was exhaustive). `INSUFFICIENT_EVIDENCE` — only part of the answer could be supported; the answer states what could and could not be confirmed, and why. |
| `insufficiency_reason` | Set only for `INSUFFICIENT_EVIDENCE`: what is missing and why. |
| `review_outcome` | Observability only: which internal review result produced the status (`PASS`, `REWRITE`, `INSUFFICIENT_EVIDENCE`, `NOT_RUN`, `UNREADABLE`). |

The status is **model-assessed**, not a guarantee. `INSUFFICIENT_EVIDENCE` does not mean the proposition is false or that no authority exists; it means bounded research did not gather enough to answer reliably.

**Evidence status (as of 2026-10-20).** `evidence.status` is the answer review's own result; the interim marker used from 2026-10-17 (every answer `INSUFFICIENT_EVIDENCE` with a fixed "unverified" reason) is withdrawn. The answer text carries no evidence-status line.

The status is not a legal verification of the answer. How to present `evidence` is up to the client: see [Presenting evidence and sources](#presenting-evidence-and-sources).

### Levels and cost (`level`, `cost`, `cost_status`)

`get_job` for a `fast_legal` job returns the job's `level` (`"medium"`, `"high"` or `"large"`) together with `cost` and `cost_status` (the general rules are in [Cost](#cost-cost-cost_status)):

| `level` | While `processing` | Once `completed` or `failed` |
|---|---|---|
| `medium` | `cost: null`, `cost_status: "unsupported"` | `cost: null`, `cost_status: "unsupported"` |
| `high`, `large` | `cost: null`, `cost_status: "not_final"` | `cost: {"amount_micros": <int>, "currency": "USD", "final": true}`, `cost_status: "settled"`. A failed job is settled at `amount_micros: 0`. |

`answer_markdown` (and the `fast_answer` artifact) is the answer alone. It does not include a cost line; read the charge from `cost`.

### Presenting evidence and sources

AurCounsel Fast Legal is meant to give practical, accurate legal analysis and advice. The answer in `answer_markdown` is the main content; `evidence` is supporting status information, not a score of whether the legal conclusion is correct.

- **You do not have to show `evidence.status` or its reason next to the answer.** You may leave it out of the main answer area or place it in a secondary details area.
- **Do keep real limitations accurate.** When a reply reports a genuine insufficiency (`INSUFFICIENT_EVIDENCE` with its own `insufficiency_reason`), a failed job, or another concrete limitation, do not present the answer as verified.
- **Use `sources` for legal sources.** You can offer expandable statute text, judgment excerpts and links, and distinguish what this job retrieved from citations it did not confirm (`not_retrieved`), as recorded per entry.
- `sources: null` means no source data is delivered for the job; it does not mean the job did no retrieval.
- Neither the presence of sources nor any evidence status guarantees that the legal conclusion is correct.

A failed `fast_legal` job is `status: "failed"` with no answer; `failure.error_code` is `RETRIEVAL_FAILED` (no statute or judgment could be retrieved, so no answer was written) or `FAST_UNAVAILABLE` (the run did not complete).

An insufficient answer has the same shape, with `status: "INSUFFICIENT_EVIDENCE"` and its own `insufficiency_reason`.

### Sources (`sources`, `sources_summary`)

When a `fast_legal` job is `completed`, `get_job` also returns `sources`: the statutes and judgments that `answer_markdown` cites, each with what this job actually retrieved of it. `sources_summary` counts them. Both are `null` while the job is not completed, when it failed, and on jobs submitted before sources were introduced (2026-10-17). `null` means that no source data is delivered for that job; it does **not** mean the job did no retrieval.

Read `answer_markdown` and `sources` together, from the same `completed` reply: that pair is the result.

Sources are built from the final answer, after the evidence review and any rewrite, not from the draft streamed while the answer was being written. A citation that the review removed from the answer is not listed. Every entry's `cited_as` is text that appears in `answer_markdown`. Nothing in an entry is generated: texts, dates, courts and links are only what retrieval returned, and a citation nothing retrieved has its content `null`.

**A listed source does not mean the answer's legal analysis is correct**, and it does not mean every citation was verified. Read `retrieval` on each entry, and see [Presenting evidence and sources](#presenting-evidence-and-sources).

Fields of every entry:

| Field | Type | Meaning |
|---|---|---|
| `kind` | string | `statute`, `judgment` or `interpretation` (a constitutional interpretation, 釋字第N號). |
| `cited_as` | string | The citation exactly as it is written in `answer_markdown`. Use it to find the citation in the answer. |
| `retrieval` | string | What this job obtained of the source; see the tables below. |
| `tool` | string \| null | The retrieval tool that returned it (`search_statutes`, `get_article`, `search_judgments`, `read_judgment`, …). `null` when nothing was retrieved. |
| `arguments` | object \| null | Identity only: `{"law", "article"}` for a statute; for a judgment `{"doc_id"}` when the job has its `doc_id`, else `{"court", "case_number"}`. Search queries are never included. |
| `quote_not_found` | boolean \| null | The answer put a passage in quotation marks beside this source that is not in the text retrieved for it — for a statute, a passage given as the article's words with any sentence that is not in the retrieved article. `null` when nothing was retrieved to check a quote against (`retrieval` `not_retrieved` or `cited_in_retrieved_judgment`). |
| `cited_item_not_found` | string \| null | Statutes only: the 第N項 / 第N款 the answer cites that the retrieved article does not have (e.g. `"第2項"`), else `null`. |
| `quote_marked_as_gist` | boolean | Such a passage was turned into a paraphrase in the answer (「…」 → （意旨：…）). |

Statutes:

| `retrieval` | Meaning |
|---|---|
| `text` | The article was looked up by name (`get_article`) and its text returned. |
| `excerpt` | A search returned the article with a passage of its text. |
| `listed` | A search listed the article without text. |
| `not_retrieved` | The answer cites it, but this job's retrieval record does not show it was retrieved. Treat it as not confirmed by this job. |

| Statute field | Meaning |
|---|---|
| `law`, `article` | The act name and article number as retrieved (for example 「中華民國刑法」, 「第 277 條」). |
| `text` | The retrieved text, or `null`. |
| `text_truncated` | `true` when the retrieved passage was cut short (the upstream marks it with an ellipsis); the text is then **not** the full article. `null` when there is no text. |
| `url` | The official link the upstream returned: the law's page on the national law database, not a per-article page. `null` when none. |
| `version_date` | The version date the upstream returned, or `null`. |

Interpretations (`kind: "interpretation"`): `retrieval` is `read`, `excerpt`, `listed`, `cited_in_retrieved_judgment` (named inside a retrieved judgment, not itself retrieved) or `not_retrieved`; `number` (釋字第N號), `decision_date`, `excerpt`, `url` (the Constitutional Court's page) and `full_text` come from what was retrieved, and are `null` when nothing was. Fast lists the interpretations most relevant to each judgment search it makes; an interpretation the answer names that was not retrieved is `not_retrieved`.

Judgments:

| `retrieval` | Meaning |
|---|---|
| `read` | The judgment was opened (`read_judgment`). `full_text.complete` is `true` when all of it was read, `false` when only part was; `full_text` gives `chars_read` and `total_chars`. This says what the service read. The reply itself still carries only the search `excerpt` (or none), not the text that was read. |
| `excerpt` | A search returned the judgment with an excerpt only. |
| `listed` | A search listed the judgment without an excerpt. |
| `cited_in_retrieved_judgment` | Not retrieved itself; it is named inside the text of a judgment this job did retrieve. Content is `null`. |
| `not_retrieved` | The answer cites it, but this job's retrieval record does not show it was retrieved. Content is `null`. Treat it as not confirmed by this job. |

| Judgment field | Meaning |
|---|---|
| `court`, `case_number`, `decision_date` | As retrieved. |
| `doc_id` | The judgment this job obtained; `read_judgment(doc_id)` opens that same one. `null` when `retrieval` is `not_retrieved` or `cited_in_retrieved_judgment`, and for jobs from before `doc_id` existed. |
| `case_category` | 民事, 刑事 or 行政, from `doc_id` (as in `search_judgments`); `null` when `doc_id` is. |
| `excerpt` | The search excerpt, or `null`. The text read with `read_judgment` is not included. |
| `url` | The judgment's page on the Judicial Yuan's judgment system, as retrieved, or `null`. |
| `full_text` | `{"complete", "chars_read", "total_chars"}` for a read judgment, otherwise `null`. |

`sources_summary`:

| Field | Meaning |
|---|---|
| `cited` | Number of entries in `sources`. One source cited several times is one entry. |
| `by_retrieval` | Entries per `retrieval` value. |
| `omitted_from_answer` | Citations the evidence review took out of the answer (an unverified case number replaced by 「一則未經本次查核的裁判（字號從略）」). They are not in `sources`. |
| `not_in_answer` | Citations whose text is not in the delivered answer. They are not in `sources`. |
| `retrieved_not_cited` | `{"statutes", "judgments", "interpretations"}`: distinct retrieved results the answer does not cite. Only counted; they are not in `sources`. |

A completed reply observed live on 2026-10-17. `job_id` and `answer_markdown` are replaced, only three of the eight `sources` entries are kept, and their `text` / `excerpt` are shortened for this document. `text_truncated` describes the retrieved text, not this shortening:

```json
{
  "ok": true,
  "job_id": "0123456789abcdef",
  "capability": "fast_legal",
  "status": "completed",
  "progress": null,
  "answer_markdown": "...",
  "evidence": {
    "status": "COMPLETE",
    "insufficiency_reason": "",
    "review_outcome": "PASS"
  },
  "draft_check": {
    "class": "A",
    "changes": 0
  },
  "sources": [
    {
      "kind": "statute",
      "cited_as": "刑法第277條",
      "retrieval": "text",
      "law": "中華民國刑法",
      "article": "第 277 條",
      "text": "傷害人之身體或健康者，處五年以下有期徒刑、拘役或五十萬元以下罰金。\r\n犯…",
      "text_truncated": false,
      "url": "https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=C0000001",
      "version_date": null,
      "tool": "get_article",
      "arguments": {
        "law": "中華民國刑法",
        "article": "第 277 條"
      },
      "quote_not_found": false,
      "quote_marked_as_gist": false
    },
    {
      "kind": "judgment",
      "cited_as": "臺灣高等法院臺中分院101年度上易字第350號",
      "retrieval": "excerpt",
      "court": "臺灣高等法院臺中分院",
      "case_number": "101年度上易字第350號",
      "decision_date": "2012-07-24",
      "excerpt": "[理由，推定為法院判斷] ⒈按「對於現在不法之侵害，而出於防衛自己或他人…",
      "url": "https://judgment.judicial.gov.tw/FJUD/data.aspx?ty=JD&id=TCHM%2C101%2C%E4%B8%8A%E6%98%93%2C350%2C20120724%2C1",
      "full_text": null,
      "tool": "search_judgments",
      "arguments": {
        "court": "臺灣高等法院臺中分院",
        "case_number": "101年度上易字第350號"
      },
      "quote_not_found": false,
      "quote_marked_as_gist": false
    },
    {
      "kind": "judgment",
      "cited_as": "最高法院87年度台上字第3720號",
      "retrieval": "cited_in_retrieved_judgment",
      "court": null,
      "case_number": null,
      "decision_date": null,
      "excerpt": null,
      "url": null,
      "full_text": null,
      "tool": null,
      "arguments": null,
      "quote_not_found": false,
      "quote_marked_as_gist": false
    }
  ],
  "sources_summary": {
    "cited": 8,
    "by_retrieval": {
      "excerpt": 5,
      "text": 1,
      "cited_in_retrieved_judgment": 2
    },
    "omitted_from_answer": 0,
    "not_in_answer": 0,
    "retrieved_not_cited": {
      "statutes": 8,
      "judgments": 2
    }
  },
  "artifacts": [
    {
      "name": "fast_answer",
      "ready": true
    }
  ]
}
```

A citation with nothing retrieved has this shape. This entry is illustrative, not a capture:

```json
{"kind": "statute", "cited_as": "民法第184條", "retrieval": "not_retrieved", "law": null, "article": null, "text": null,
 "text_truncated": null, "url": null, "version_date": null, "tool": null, "arguments": null,
 "quote_not_found": false, "quote_marked_as_gist": false}
```

Sources are stored with the job's result and are readable only by the identity that submitted the job (another identity gets `403 Forbidden`). They are not removed after one hour the way streamed events are.

Jobs and artifacts are scoped to the authenticated identity; another identity reading this job gets `403 Forbidden`.

---

## Synchronous lookups: `get_article`, `search_statutes`, `search_judgments`, `search_interpretations`, `search_rulings`, `read_judgment`, `get_laws`

These seven tools answer at once: they create no job and are not charged. The arguments of each lookup call (and of `fast_legal`) and a summary of what it returned (how many results, and each result's identifiers and score) are retained on the service side for quality maintenance. Six of them call no model; `search_statutes` rewrites a legal concept or a plain-language query before searching (see [`search_statutes`](#search_statutes)). They read the same statute and judgment sources Fast Legal's research reads, so an article read here is the same text Fast Legal works from, with the same act names and status. Measured on 2026-10-20: `get_article` about 0.4 s, `search_judgments` about 1.8 s, `read_judgment` about 0.4–1 s. `search_statutes` measured on 2026-10-23 over 55 test queries with `top_k` 20, none asked before: an act and article number p50 0.4 s; any other query p50 2.2 s, with or without `level` (the slowest 4.5 s without `level`, 5.0 s with it); a query asked before answers almost at once.

### Statute names and status

`get_article` and `search_statutes` (and Fast Legal's research) read two tables LegalOS rebuilds once a day, **from official APIs only**:

- **Names.** Short and former names of acts from 立法院開放資料 ID301 法律名稱檔 (`lawSynonym`, `usedFor`), with common short names lawyers write (民訴, 刑訴, 行訴, 強執法, 國賠法, 家事法, 租賃條例, 勞退條例, 職安法, 性平法, 公平法, 證交法, 公寓大廈條例, 勞基法, 消保法, 個資法, 刑法, 道交條例, …). A short name that could mean more than one act is not used.
- **Status.** 法務部全國法規資料庫 OpenAPI: `LawAbandonNote` (廢), `LawModifiedDate` and `LawEffectiveNote`.

On every statute result:

| Field | Meaning |
|---|---|
| `status` | `in-force`; `repealed` (the act is repealed: 出版法, 動員戡亂時期臨時條款, 基本工資審議辦法); `not-yet-effective` — either the act is not yet in force, or **this article's promulgated wording is not yet in force** (民法第1223條, amended 2026-08-17, in force six months after promulgation: the text returned is the new wording, and the earlier wording still applies until then); `unknown` when the source cannot say. |
| `amended_on` | The act's last amendment date (`LawModifiedDate`), `YYYY-MM-DD`. |
| `pcode` | The act's 法規代號 on the national law database (`B0000001` for 民法), the key [`get_laws`](#get_laws) takes; `null` for an act that is not on it. |
| `url` | The act's page on the national law database (全國法規資料庫): the whole act. |
| `article_url` | This article's own page on the national law database — `https://law.moj.gov.tw/LawClass/LawSingle.aspx?pcode=<act>&flno=<article>` (第 888 條 → `flno=888`, 第 191 條之 3 → `flno=191-3`) — for acts and administrative orders alike. `null` when there is none: a result that is a whole act, an act that is not on the national law database, or an article number that cannot be read as exactly one article. Use `url` then. |
| `effective_note` | When the act or the article is not yet in force: the official note, verbatim (「一百十五年八月十七日修正公布第 1223 條條文，自公布六個月後施行。」). Absent otherwise. |

When a note's date passes, the next day's rebuild takes the mark off.

**Errors.** A refusal is `{"ok": false, "error_code": ..., "message": ..., "context": {...}}`:

| `error_code` | Meaning | `context` |
|---|---|---|
| `NOT_FOUND` | The source has no such article, or has not collected the judgment (`read_judgment`: `detail` `judgment_not_in_source`, 來源未收錄此裁判 — this does not mean it does not exist; many judgments of earlier years are not collected). An answer about the sources, not a failure; do not retry. | `reason`, and the article or case asked for |
| `INVALID_ARGUMENT` | The arguments cannot be used: an empty or over-long (120 characters) query, an unreadable article number, a `top_k` / `max_chars` out of range, `around` together with `offset`, a judgment named by neither `doc_id` nor `court` + `case_number`, a `case_category` other than 民事 / 刑事 / 行政; and `read_judgment`'s `detail` `judgment_case_category_ambiguous` (below). | `field` when one argument is at fault, `reason`; `candidates` for an ambiguous case number |
| `RETRIEVAL_FAILED` | The source failed this time; nothing is wrong with the request. Try again later. | none |

A search that matches nothing is `ok: true` with an empty `results` list. **Rate limit:** the MCP endpoint's per-caller limit (120 calls a minute) applies; there is no separate limit for these tools.

## `get_laws`

Look up acts by 法規代號 (`pcode`) or by name — the full name, a common short name or a former name, through the same name table as `search_statutes` — up to 50 at once. Synchronous: no job, no model, no charge; it reads the official tables rebuilt daily (see [Statute names and status](#statute-names-and-status)).

Arguments: `laws` — a list of 1–50 pcodes and / or act names. An empty list, more than 50, or an entry that is not text answers `INVALID_ARGUMENT` (`context.field` `laws`).

The result is `{"ok": true, "results": [...], "elapsed_ms": ...}`, one entry per query, in the order asked:

| Field | Meaning |
|---|---|
| `query` | The pcode or name as sent. |
| `found` | `false` when no act matches; the entry then has only `query` and `found`. |
| `pcode` | The act's 法規代號. |
| `name` | The act's current name (勞基法 → 勞動基準法, 電腦處理個人資料保護法 → 個人資料保護法). |
| `level` | `法律` or `行政命令`, as on statute results. |
| `status` | `in-force`, `repealed` or `not-yet-effective` (the act itself is not yet in force). |
| `amended_on` | The act's last amendment date, `YYYY-MM-DD`. |
| `url` | The act's page on the national law database. |

```json
{"ok": true, "results": [
  {"query": "勞基法", "found": true, "pcode": "N0030001", "name": "勞動基準法", "level": "法律", "status": "in-force", "amended_on": "2024-07-31", "url": "https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=N0030001"},
  {"query": "N0030006", "found": true, "pcode": "N0030006", "name": "勞工請假規則", "level": "行政命令", "status": "in-force", "amended_on": "2026-09-30", "url": "https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=N0030006"},
  {"query": "查無此法", "found": false}
], "elapsed_ms": 1}
```

**Full-text snapshots.** Since 2026-10-23 16:52 UTC, each daily rebuild also keeps the full text of every act (法律 and 命令) whenever its content changes, from the 法務部全國法規資料庫 OpenAPI only (`https://law.moj.gov.tw/api/Ch/Law/JSON` and `/api/Ch/Order/JSON`: the act's `LawName`, `LawLevel`, `LawURL`, `LawModifiedDate`, `LawEffectiveDate`, `LawEffectiveNote`, `LawAbandonNote`, `LawHistories` and its `LawArticles` — `ArticleNo`, `ArticleContent`), never a web page. Earlier versions are kept, not overwritten. These snapshots are what the change events (coming next) compare.

## Change events: `list_law_changes`, `get_law_change`

> **Live since 2026-10-30 21:21 UTC.** The first events are the acts whose official data changed between the snapshots of 2026-10-23 and 2026-10-30. The example below is a real event, as the tools returned it.

Both are synchronous lookups (the `lookup` permission): no job, no model, no charge. Each event comes from comparing two daily snapshots of one act's official full text (法務部全國法規資料庫 OpenAPI only). Events are only ever added, never changed or removed, and are kept for at least a year.

**`list_law_changes(since_seq=0, limit=100)`** returns `{"ok": true, "changes": [event, ...], "next_seq": n}`: every event with `seq` greater than `since_seq`, oldest first, at most `limit` (1–500). Send `next_seq` as `since_seq` next time; it equals `since_seq` when there is nothing new. A negative `since_seq` or a bad `limit` answers `INVALID_ARGUMENT`.

| Event field | Meaning |
|---|---|
| `change_id` | Fixed identifier of the event. |
| `seq` | Order of the events; only grows. |
| `pcode`, `name` | The act's 法規代號 and current name. |
| `old_name` | The former name when the event is `renamed`, else `null`. |
| `types` | One or more of `amended` (an article's text changed, or the act's amendment date moved with no article change), `articles_added`, `articles_deleted` (an article disappears or its text becomes 「（刪除）」), `promulgated_not_effective` (the act's official effective note names wording promulgated and not yet in force), `now_effective` (that wording takes effect), `abolished`, `renamed`, `text_corrected` (官方資料更正: an article's text changed while the official amendment date did not — the official data was corrected, the act was not amended; `amended_on` is `null` and the articles are listed under `amended` / `added` / `deleted` as usual). |
| `promulgated_on`, `amended_on` | `YYYY-MM-DD` from the official data (`LawModifiedDate`, or the date in the effective note's item); `amended_on` is `null` on `text_corrected`. |
| `effective_on` | `YYYY-MM-DD`, or `null` when the official data gives no date (「施行日期，由行政院定之」). |
| `effective_basis` | How `effective_on` was obtained: `official_date` — the date is written in the official data (`LawEffectiveDate`, or the note's 「自 X 年 X 月 X 日施行」); `statutory_rule` — worked out from the note's own wording: 「自公布日施行」 takes effect on the third day counting the day of promulgation (中央法規標準法第 13 條: promulgated 8/17 ⇒ in force 8/19), and 「自公布後 N 個月 / 年施行」 on the same day N months / years later (promulgated 2026-08-17, six months ⇒ 2027-02-17; checked against every act in the official data that also states its date); `null` when there is no date. |
| `effective_note` | The official effective note's item this event is about, verbatim; `null` when there is none. |
| `detected_on` | The day the change was found, `YYYY-MM-DD`. |
| `articles` | `{"amended": [...], "added": [...], "deleted": [...], "not_yet_effective": [...], "whole_act": bool}` — article numbers written as statute results write them (「第 888 條」, 「第 15-1 條」); `not_yet_effective` lists what a `promulgated_not_effective` or `now_effective` event covers, and `whole_act` is `true` when that is the whole act. |
| `has_diff` | Whether `get_law_change` has the article-by-article comparison. |
| `url` | The act's page on the national law database. |
| `refers_to` | On `now_effective`: the `change_id` of the promulgation event it follows. `null` otherwise. |

A `now_effective` event is added on the day its `effective_on` comes, or — when no date was given — on the day the official note stops naming that wording.

**`get_law_change(change_id)`** returns the event with `diff`: one entry per changed article, `{"article", "type" (amended / added / deleted), "old_text" (null for an added article), "new_text" (null for a deleted one), "article_url"}`. The texts are the official `ArticleContent` exactly as given, line breaks (`\r\n`) included. `has_diff` is `false` and `diff` is `[]` when there is no comparison (a `now_effective` event, or a snapshot that cannot be read); the other fields are as usual. An unknown `change_id` answers `NOT_FOUND`.

Example (a real event: 個人資料保護委員會籌備處辦事細則, amended 2026-10-21, found 2026-10-30) — `list_law_changes(since_seq=7, limit=1)`:

```json
{
 "ok": true,
 "changes": [
  {
   "seq": 8,
   "change_id": "I0010101:20261030T114001-cc9a1ded23e8dbbc",
   "pcode": "I0010101",
   "name": "個人資料保護委員會籌備處辦事細則",
   "old_name": null,
   "types": [
    "amended",
    "articles_added"
   ],
   "promulgated_on": "2026-10-21",
   "effective_on": null,
   "effective_basis": null,
   "effective_note": null,
   "amended_on": "2026-10-21",
   "detected_on": "2026-10-30",
   "articles": {
    "amended": [
     "第 3 條",
     "第 12 條"
    ],
    "added": [
     "第 9-1 條"
    ],
    "deleted": [],
    "not_yet_effective": [],
    "whole_act": false
   },
   "has_diff": true,
   "url": "https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=I0010101",
   "refers_to": null
  }
 ],
 "next_seq": 8
}
```

`get_law_change(change_id)` for that event — the old and new texts are the official `ArticleContent` of the two snapshots, verbatim:

```json
{
 "ok": true,
 "seq": 8,
 "change_id": "I0010101:20261030T114001-cc9a1ded23e8dbbc",
 "pcode": "I0010101",
 "name": "個人資料保護委員會籌備處辦事細則",
 "old_name": null,
 "types": [
  "amended",
  "articles_added"
 ],
 "promulgated_on": "2026-10-21",
 "effective_on": null,
 "effective_basis": null,
 "effective_note": null,
 "amended_on": "2026-10-21",
 "detected_on": "2026-10-30",
 "articles": {
  "amended": [
   "第 3 條",
   "第 12 條"
  ],
  "added": [
   "第 9-1 條"
  ],
  "deleted": [],
  "not_yet_effective": [],
  "whole_act": false
 },
 "has_diff": true,
 "url": "https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=I0010101",
 "refers_to": null,
 "diff": [
  {
   "article": "第 3 條",
   "type": "amended",
   "old_text": "本處設下列組、室：\r\n一、綜合企劃組，分二科辦事。\r\n二、法制事務組，分三科辦事。\r\n三、查核規劃組，分三科辦事。\r\n四、隱私科技組，分三科辦事。\r\n五、秘書室。\r\n六、人事室。\r\n七、主計室。",
   "new_text": "本處設下列組、室：\r\n一、綜合企劃組，分二科辦事。\r\n二、法制事務組，分三科辦事。\r\n三、查核規劃組，分三科辦事。\r\n四、隱私科技組，分三科辦事。\r\n五、秘書室。\r\n六、人事室。\r\n七、政風室。\r\n八、主計室。",
   "article_url": "https://law.moj.gov.tw/LawClass/LawSingle.aspx?pcode=I0010101&flno=3"
  },
  {
   "article": "第 9-1 條",
   "type": "added",
   "old_text": null,
   "new_text": "政風室掌理本處政風事項。",
   "article_url": "https://law.moj.gov.tw/LawClass/LawSingle.aspx?pcode=I0010101&flno=9-1"
  },
  {
   "article": "第 12 條",
   "type": "amended",
   "old_text": "本細則施行日期，由行政院定之。",
   "new_text": "本細則施行日期，由行政院定之。\r\n本細則修正條文自發布日施行。",
   "article_url": "https://law.moj.gov.tw/LawClass/LawSingle.aspx?pcode=I0010101&flno=12"
  }
 ]
}
```

## `get_article`

Returns `law` (the act's full name), `article`, `text` (the whole article, paragraphs and items), `status`, `level` (法律 / 行政命令), `amended_on` (the act's last amendment date, `YYYY-MM-DD`), `effective_note` (only when there is one), `url` and `id`. `law` accepts the act's full name, a short name (勞基法, 民訴, 租賃條例) or a former name (電腦處理個人資料保護法 → 個人資料保護法); see [Statute names and status](#statute-names-and-status).

### Live description (verbatim)

```text
Read one statute article: the act's full name, the article number, its whole text (paragraphs and items), status (in-force /
    repealed / not-yet-effective / unknown), the act's last amendment date (amended_on), effective_note when there is one, and a link and
    an identifier. Short and former names are accepted (勞基法, 民訴, 電腦處理個人資料保護法 → the act). Synchronous: no job, no charge.

    Args:
        law: The act, e.g. 民法, 勞動基準法 or 勞基法.
        article: The article number only, e.g. 184, 第184條, 第一百八十四條 or 7-2.

    Errors: NOT_FOUND (no such article), INVALID_ARGUMENT (the article number cannot be read), RETRIEVAL_FAILED (the source failed).
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "law": {
      "title": "Law",
      "type": "string"
    },
    "article": {
      "title": "Article",
      "type": "string"
    }
  },
  "required": [
    "law",
    "article"
  ],
  "title": "get_articleArguments",
  "type": "object"
}
```

## `search_statutes`

Returns `results`, most relevant first, each with the fields of `get_article` and `score`. `law` (full, short or former name) searches only that act; `level` (`law` / `order`) returns only acts or only administrative orders: the query is rewritten and ranked the same way as without `level`, and then only that level is kept (if that leaves fewer than `top_k`, the same search at that level fills the rest). The list is filled up to `top_k`: after the articles that match well come those that match less well, still most relevant first (look at `score`); fewer than `top_k` only when the source has no more.

**What `query` can be** (since 2026-10-23):

- **An act and an article number** — 民法184, 民法 184, 民法第184條, 民法第一百八十四條, 民法一八四, 民法第184條之1, 民法184-1, 勞基法 84-1, 勞動基準法第9條第1項 (項 and 款 are ignored; the article is returned). The first result is that article, the same as `get_article` returns. An article that does not exist (民法9999) is searched as words; no match is an empty list, not an error. A numeral inside an act's name is not an article number: 二二八事件處理及賠償條例 is searched as an act.
- **An act's name alone** — full, short or former name (出版法, 電腦處理個人資料保護法): the articles of that act, under its current name.
- **Words**, with 且 / 或 / 排除:

| Syntax | Meaning | Example |
|---|---|---|
| space, `&`, `＆` | and (且) | `押金 租賃契約 返還` |
| `+`, `＋` | or (或): each side is searched, and the results alternate | `租賃+借貸` |
| a leading `-`, `－` | exclude (排除): no result whose text or act name contains the word | `租賃 押金 -房屋` |

An exclusion is applied while searching, before the list is cut to `top_k`, so excluded results do not take places. The dash inside an article number (184-1) is not an exclusion. A query made only of excluded words is `INVALID_ARGUMENT`.

- **A legal concept or plain language** (不當得利, 老闆不給加班費) — any query that is not an article number or an act's name is first rewritten into the articles that decide it, and those are searched together with the query's own words and the headings of the acts (不當得利 is the 民法 heading over 第179條). Each suggested article is read from the source; one that does not exist is dropped. A new query waits for its rewrite to finish, up to 4.5 seconds (most take 1–4 seconds); a query asked before answers almost at once. Only a rewrite slower than that is not waited for: what it has suggested by then is used, it still finishes in the background, and calling the same query again a little later gives the full result. Whatever `rewrite` says, the results fill `top_k` (with `level`, also from the rewrite's searches at that level); fewer only when the source has no more.

**Same query, same results.** A query's rewrite and its searches are kept until the statute tables change (they are rebuilt once a day) or the service restarts, so the same query with the same arguments returns the same results all day; a repeated query also answers faster. The result's `rewrite` says what this call used:

| `rewrite` | Meaning |
|---|---|
| `applied` | The whole rewrite was used (just made, or kept from an earlier call of the same query). |
| `timed_out` | The rewrite was not finished within 4.5 seconds; this call used what had arrived. Calling the same query again a little later uses all of it. |
| `not_applicable` | This query is not rewritten: an article number, an act's name, or 且 / 或 / 排除 syntax. |
| `failed` | The rewrite could not be made this time; the results come from the search alone. Not kept, so a later call tries again. |

Repealed acts and articles not yet in force are returned with their `status` rather than left out (a search for 出版法 shows 出版法, `repealed`). Unless the query names an act, repealed articles come after current ones.

### Live description (verbatim)

```text
Search statute articles by relevance. An act and an article number (民法184, 民法第一百八十四條, 刑法185-3, 勞基法 84-1, common short
    names included) returns that article first, as get_article does; an act's name alone searches that act. Words separated by spaces
    or & must all apply (且); + separates alternatives (或); a word with a leading - excludes results whose text or act name contains
    it (排除), e.g. 租賃 押金 -房屋. Each result: the act, the article number, the text (or an excerpt), status (in-force / repealed /
    not-yet-effective / unknown), amended_on, effective_note when there is one, level, the relevance score, a link and an identifier.
    Any other query may be in plain language (老闆不給加班費): besides the words, it is matched against the headings of the acts and
    against the articles suggested for it, each read from the source. Synchronous: no job, no charge.

    Args:
        query: Words a statute would use (法典的用語), e.g. 押金 租賃契約 返還, or an act and article; at most 120 characters.
        law: Only results from this act (full or common short name).
        level: law = acts only; order = administrative orders only; omitted = both.
        top_k: How many results, 1–30 (default 10).

    Errors: INVALID_ARGUMENT (an empty or over-long query, a bad top_k), RETRIEVAL_FAILED (the source failed). No match is an empty list.
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "query": {
      "title": "Query",
      "type": "string"
    },
    "law": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Law"
    },
    "level": {
      "anyOf": [
        {
          "enum": [
            "law",
            "order"
          ],
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Level"
    },
    "top_k": {
      "default": 10,
      "title": "Top K",
      "type": "integer"
    }
  },
  "required": [
    "query"
  ],
  "title": "search_statutesArguments",
  "type": "object"
}
```

## `search_judgments`

Returns `results`: `court`, `case_number`, `title`, `decision_date`, `passage` (the matching passage, with the source's section labels in brackets), `passage_at` (for `read_judgment` `around`), `roles` (those labels: 「理由，推定為法院判斷」 is the court's reasoning; 「未確認為法院判斷」 may be a party's argument), `doc_id`, `url`, `score`. `court` keeps only that court's judgments.

Each result also carries three fields read from the judgment itself — never guessed, `null` when they cannot be read:

| Field | Meaning |
|---|---|
| `case_category` | 民事 / 刑事 / 行政, from the court code that begins `doc_id`. |
| `decision_kind` | 判決 / 裁定, from `title`. |
| `decision_year` | The ROC year (an integer), from `case_number` (「112年度…」 ⇒ `112`). |
| `case_status` | Where the case stands: `final` (this is the case's last decision), `same_case` (the same case has other documents at that court), or another status the source gives; `null` when it gives none. |
| `takedown` | Present only for a judgment on the Judicial Yuan's takedown list: the source's label (e.g. `deleted_on`), shown rather than hidden. |
| `final_doc_id` | The `doc_id` of the case's last document; `null` when the source gives none. |
| `cited_by_count`, `cited_by_levels` | How many other cases' judgments cite this one in their reasoning, and by the citing court's level (`supreme`, `high`, `district`, `other`). A floor: the same case's other instances and rulings are not counted, nor a citation written another way. |

**Filters** (all optional; the search itself is filtered, so they do not use up the result limit):

| Argument | Meaning |
|---|---|
| `case_category` | Only this kind of case: 民事, 刑事, 行政, 家事, 懲戒 or 其他. |
| `decided_from`, `decided_to` | Only judgments decided in or after / in or before this year — an ROC year (`110`) or an AD year (`2021`). |
| `cites_article` | Only judgments whose reasoning cites this article, or every article of a list: 「民法第252條」, 「民法 252」, 「土地法第34條之1」. `query` is still required. |
| `court_only` | `true`: search only what the court itself wrote (its reasoning and 主文), not a party's argument. A judgment whose reasoning is only a combined 事實及理由 (mostly 簡易判決) is then not found. |
| `order_by` | `relevance` (default); `cited_by` — the most relevant judgments, ordered by `cited_by_count`; `relevance_and_cited_by` — relevance plus the count. |

At most **10** judgments are searched per call, whatever `top_k` asks.
**How `court` is applied.** For 最高法院 and 最高行政法院 the search itself is limited to the supreme level, and each result's court is then checked by name (`filtered_in_search: true`). Any other court filters the search's top results, so a long query whose closest judgments come from other courts can leave none (`filtered_in_search: false`). With `court`, the answer carries `court_filter`: `requested`, `matched` (how many were of that court), `searched` (how many were searched), `filtered_in_search` and, when `matched` is 0, `note` — 「前 N 筆結果中沒有該法院的判決;可縮短或改寫查詢再試」. A 0 there means the filter found none among those results, not that the court has no such judgment; shorten or reword the query and try again.

### Live description (verbatim)

```text
Search court judgments for how courts decide a point. Each result: the court, the case number, the decision date, the matching
    passage, its position (passage_at, for read_judgment's around) and the doc_id. roles lists the section labels the source puts on the
    passage — 「理由，推定為法院判斷」 is the court's own reasoning; 「未確認為法院判斷」 may be a party's argument. Each result also gives
    case_category (民事 / 刑事 / 行政, from the doc_id's court code), decision_kind (判決 / 裁定, from the title), decision_year (the
    ROC year, from the case number) — each null when it cannot be read from the judgment — and case_status, where the case stands in
    the source's database, not whether the judgment is legally final (確定): final — the database's last judgment of the case;
    affirmed — an appeal, 抗告 or retrial against it was dismissed, so it stands; reversed — set aside (wholly or in part) without
    remand; remanded — set aside and sent back, so the case has a later judgment; reviewed — heard by a higher court whose holding is
    none of these or cannot be read (read that judgment); same_case — not itself reviewed, another document of the same case at that
    court (e.g. a ruling); null when not given. Reviewed more than once, the strongest outcome is shown (reversed > remanded >
    affirmed > reviewed). final_doc_id is the database's last document of the case. Also cited_by_count — how many other cases' judgments cite it in their reasoning — with cited_by_levels (the citing
    courts' levels). The count is a floor: the same case's other instances, rulings and citations written another way are not counted.
    At most 10 judgments are searched.
    Synchronous: no job, no charge.

    Args:
        query: How a court's reasoning would put it, e.g. 共同正犯在合同意思範圍內; at most 120 characters. Required, also with
            cites_article.
        court: Only judgments of this court, e.g. 最高法院 (matched within the court's name). 最高法院 and 最高行政法院 are filtered in the
            search itself (both are the supreme level, so each result's court is then checked by name); any other court filters the
            search's top results, so a long query whose top results come from other courts can leave none. court_filter says how many
            were searched and matched and whether the search itself was filtered — shorten or reword the query and try again.
        top_k: How many results, 1–20 (default 5).
        case_category: Only this kind of case: 民事, 刑事, 行政, 家事, 懲戒 or 其他.
        decided_from: Only judgments decided in or after this year — an ROC year (e.g. 110) or an AD year (e.g. 2021).
        decided_to: Only judgments decided in or before this year, written the same way.
        cites_article: Only judgments whose reasoning cites this article (or every one of a list), e.g. 民法第252條, 勞基法第11條 or
            土地法第34條之1.
        court_only: Search only what the court itself wrote (its reasoning and 主文), not a party's argument. Judgments whose reasoning
            is only a combined 事實及理由 (mostly 簡易判決) are then not found.
        order_by: relevance (default); cited_by — the most relevant judgments, ordered by how many other judgments cite them;
            relevance_and_cited_by — relevance plus the citation count.

    Errors: INVALID_ARGUMENT (an empty or over-long query, a bad top_k, case_category, year or article), RETRIEVAL_FAILED (the source
    failed, or its filters could not be applied this time). No match is an empty list.
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "query": {
      "title": "Query",
      "type": "string"
    },
    "court": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Court"
    },
    "top_k": {
      "default": 5,
      "title": "Top K",
      "type": "integer"
    },
    "case_category": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Case Category"
    },
    "decided_from": {
      "anyOf": [
        {
          "type": "integer"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Decided From"
    },
    "decided_to": {
      "anyOf": [
        {
          "type": "integer"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Decided To"
    },
    "cites_article": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Cites Article"
    },
    "court_only": {
      "default": false,
      "title": "Court Only",
      "type": "boolean"
    },
    "order_by": {
      "default": "relevance",
      "enum": [
        "relevance",
        "cited_by",
        "relevance_and_cited_by"
      ],
      "title": "Order By",
      "type": "string"
    }
  },
  "required": [
    "query"
  ],
  "title": "search_judgmentsArguments",
  "type": "object"
}
```

## `search_interpretations`

Searches the constitutional decisions: 司法院大法官解釋 (釋字第1號至第803號) and 憲法法庭判決 (憲判字). Returns `results`, most relevant first, and `source` (the attribution below). Each result:

| Field | Meaning |
|---|---|
| `doc_id` | Pass it to [`read_judgment`](#read_judgment) to read the full text, e.g. `JYIN,84,釋字,380,19950526`. |
| `citation` | 「司法院釋字第380號解釋」 / 「111年憲判字第8號判決」. |
| `case_number`, `decision_date`, `url`, `score` | As in `search_judgments`. |
| `passage` | The matching passage; each segment headed by its section — 【解釋爭點】 / 【解釋文】 / 【理由書】 for a 釋字; for a 憲判字 the judgment's own heading (主文, or e.g. 參、形成主文之法律上意見). Segments are separated by `\n…\n`. |
| `passage_sections` | The section of each segment, in order. |
| `passage_at` | The passage's position, for `read_judgment`'s `around`. |
| `standing` | `changed` — later changed or no longer applied by a 釋字 or 憲判字, wholly or in part; `supplemented` — supplemented and still in force; `none` — checked, and no later 釋字 or 憲判字 changed or supplemented it; `unknown` — no record, or a record that is not shown (see below; never reported as `none`). |
| `changed_by`, `supplemented_by` | Who changed / supplemented this one. |
| `changes` | What this decision itself changed or supplemented (earlier 釋字, or 院字 / 院解字 interpretations, whose `target_doc_id` is null). |
| `standing_checked_through` | The last decision the status was checked against. |

Each entry of `changed_by`, `supplemented_by` and `changes`: `by` (e.g. 111年憲判字第2號), `by_doc_id`, `target`, `target_doc_id`, `relation` (變更 / 不再援用 / 補充), `scope` (全部 / 部分; null when the decision does not say), and `evidence` — the later decision's own sentence, verbatim from its text (whitespace as in the source).

**How the change status is made.** A table built from the full texts of the 釋字 and every 憲判字 in the source, by reading each sentence that names an interpretation together with 變更 / 不再援用 / 補充; not inferred by a model. On 2026-10-21, checked through 憲法法庭115年憲判字第7號判決 (2026-10-08), numbering complete for each year. Among 釋字第1號至第803號: 11 changed, 38 supplemented, 753 none, 1 unknown (釋字第528號, whose change record comes from a 釋字 that is not provided — below). `standing_checked_through` on every result names the last judgment checked; a 釋字 or 憲判字 decided after it is `unknown`.

**How it is kept up to date.** The source is checked once a day for 憲判字 after the last one checked, in order, counting only a judgment whose full text is in the source; a missing number before a later one of the same year stops the check there. A new judgment with no sentence that names an interpretation together with 變更 / 不再援用 / 補充 is added at once and `standing_checked_through` moves past it. A new judgment with such a sentence is read and classified by a person first — it is not classified automatically — and until then the check stays before it, so a status that may have changed is not reported as `none` beyond what was read.

**Search coverage.** The 釋字 have their own index. The 憲判字 are found through the judgment index (all courts), so a 憲判字 appears when it is among the closest judgments for the query.

**Source.** 「出處：司法院釋字第1號至第803號解釋取自司法院資料開放平臺（類別052）；憲法法庭判決取自司法院資料開放平臺；依該平臺授權條款註明出處。釋字第804號至第813號目前未提供。變更狀態依上開全文整理，查核至憲法法庭115年憲判字第7號判決（2026-10-08）。」 — the `source` field of every result carries this text; the date it was checked through follows the table.

**釋字第804號至第813號 are not provided** (since 2026-10-23). LegalOS uses official sources only, and these ten are not on the 司法院資料開放平臺. They are not returned by `search_interpretations`; `read_judgment` for one of them is `NOT_FOUND`; change records that come from them are not shown. Fast Legal's research does not see them either.

### Live description (verbatim)

```text
Search the constitutional decisions: 司法院大法官解釋 (釋字第1號至第803號) and 憲法法庭判決 (憲判字). Each result: doc_id (pass it to
    read_judgment), citation, case_number, decision_date, url, score, the matching passage with its section (解釋爭點 / 解釋文 / 理由書; for
    a 憲判字 主文 / 理由) and passage_at, and the change status: standing — changed (later changed or no longer applied, wholly or in part),
    supplemented (supplemented, still in force), none (checked, no later change or supplement), unknown (no record, or one not shown)
    — with changed_by, supplemented_by (who did it, with that decision's own sentence as evidence) and changes (what this one itself
    changed or supplemented).
    Read standing before relying on an interpretation: a changed one is not the law in that respect. Synchronous: no job, no charge.

    Args:
        query: A legal concept or how the decision would put it, e.g. 大學自治 學術自由 or 強制道歉 不表意自由; at most 120 characters.
        top_k: How many results, 1–8 (default 5).

    Errors: INVALID_ARGUMENT (an empty or over-long query, a bad top_k), RETRIEVAL_FAILED (the source failed). No match is an empty list.
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "query": {
      "title": "Query",
      "type": "string"
    },
    "top_k": {
      "default": 5,
      "title": "Top K",
      "type": "integer"
    }
  },
  "required": [
    "query"
  ],
  "title": "search_interpretationsArguments",
  "type": "object"
}
```

## `search_rulings`

Searches the ministries' rulings (函釋): how the authority in charge reads a provision — what counts, the standard, how it is applied. Covers the Ministry of Finance (tax rulings, 財政部各稅法令函釋, and its annual amount announcements, 年度金額公告), the Ministry of Labor, the Ministry of Economic Affairs (Company Act, Business Registration Act), the Ministry of Justice, the Financial Supervisory Commission, the Fair Trade Commission and the Personal Data Protection Commission Preparatory Office; more ministries may be added. Returns `results`, most relevant first, and `note`. Requires the `lookup` permission; synchronous, no job, no charge.

| Field | Meaning |
|---|---|
| `document_number` | The ruling's 發文字號, e.g. 「財政部74/05/29台財稅第16713號函」. Cite a ruling by its agency and document number. |
| `summary` | The ruling's 要旨 (or its subject). |
| `agency` | The issuing authority (發文機關), e.g. 勞動部, 行政院勞工委員會; `null` on a Ministry of Finance ruling. |
| `date` | The date it was issued (發文日期), as the source writes it; `null` when the source gives none. |
| `status` | 現行, 停止適用 or 已廢止, as the source marks it; `null` on a Ministry of Finance ruling. |
| `status_date`, `status_note` | When the status took effect, and the source's own note on it (e.g. that the source marks no validity and lists every ruling as current); `null` when the source gives none. |
| `act`, `article` | A Ministry of Finance ruling's tax (稅目, e.g. 所得稅法) and the provision it is filed under (所屬條次, e.g. 第14條); `null` otherwise. |
| `related_articles` | The provisions the ruling interprets, as the source lists them: `law`, `article`, `citation`; empty when none is given. |
| `passage` | The relevant passage of the ruling. |
| `doc_id`, `url`, `score` | The ruling's identifier in the source, its page, and the relevance score. |
| `source` | The attribution its licence requires, on every result. |

**A ruling is not law.** It is the authority's interpretation of a provision. Cite it by its agency and `document_number` and rest the point on the provision itself; `note` says the same.

**A ruling no longer applied is still returned.** Its `status` is 停止適用 or 已廢止: say so when citing it; it is not the authority's current view.

**Source.** Every result carries its own `source`: the ruling's collection, the site it is published on and its licence — e.g. 「勞動部函釋（laws.mol.gov.tw；政府資料開放授權條款第1版）」, 「個人資料保護委員會籌備處函釋（www.pdpc.gov.tw；CC BY 4.0）」; a Ministry of Finance ruling's is 「財政部各稅法令函釋檢索系統（政府資料開放授權條款第1版）；年度金額公告：行政院公報」. The licence requires this attribution wherever a ruling is shown, so show each ruling's with it.

### Live description (verbatim)

```text
Search the ministries' rulings (函釋) — how the authority in charge reads a provision: what counts, the standard, how it is
    applied. Covers the Ministry of Finance (tax rulings and its annual amount announcements, 年度金額公告), the Ministry of Labor, the
    Ministry of Economic Affairs (Company Act, Business Registration Act), the Ministry of Justice, the Financial Supervisory Commission,
    the Fair Trade Commission and the Personal Data Protection Commission Preparatory Office; more ministries may be added. Each result:
    document_number (發文字號), summary (要旨), passage, url, score and source; agency (發文機關), date (發文日期), status (現行 / 停止適用 /
    已廢止, with status_date and status_note, the source's own note on it) and related_articles where the ruling's source gives them;
    a Ministry of Finance ruling instead gives act (稅目) and article (the provision it is filed under). A ruling no longer applied is
    returned with its status: say so when citing it. A ruling is the authority's interpretation, not law: cite it by its agency and
    document_number and rest the point on the provision itself. Every result carries source, the attribution its licence requires
    wherever the ruling is shown. For an annual amount, write the year in the query, e.g. 115年 贈與稅 免稅額. Synchronous: no job, no
    charge.

    Args:
        query: The question in a ruling's words, e.g. 員工加班費 免稅 限額 or 特別休假 未休 工資.
        top_k: How many results, 1–10 (default 6).

    Errors: INVALID_ARGUMENT (an empty or over-long query, a bad top_k), RETRIEVAL_FAILED (the source failed). No match is an empty list.
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "query": {
      "title": "Query",
      "type": "string"
    },
    "top_k": {
      "default": 6,
      "title": "Top K",
      "type": "integer"
    }
  },
  "required": [
    "query"
  ],
  "title": "search_rulingsArguments",
  "type": "object"
}
```

## `read_judgment`

Returns `disposition` (主文), `text` (one page, at most `max_chars`), `offset`, `next_offset` (null when nothing follows; pass it as `offset` to read on), `total_chars`, `cited_articles`, `court`, `case_number`, `decision_date`, `title`, `url` and `doc_id`.

A 司法院 釋字 (e.g. `court` 司法院, `case_number` 釋字第380號) or a 憲法法庭 憲判字 (e.g. 憲法法庭, 111年憲判字第8號) also carries its change status — `standing`, `changed_by`, `supplemented_by`, `changes`, `standing_checked_through` — and `source`, exactly as in [`search_interpretations`](#search_interpretations). Any other judgment is unchanged.

**The same court and case number can be more than one judgment.** 最高法院's 民事 and 刑事 cases both use 台上字, so 97年度台上字第2624號 is a 刑事判決 and a 民事裁定. Give `case_category` (民事, 刑事 or 行政) with `court` + `case_number` to read that kind's one. Without it, a number that is more than one kind of case is not guessed: the answer is `ok: false`, `error_code` `INVALID_ARGUMENT`, `context` `{"field": "case_category", "detail": "judgment_case_category_ambiguous", "court", "case_number", "candidates": [{"doc_id", "court", "case_category", "title", "decision_date"}, …]}` (`decision_date` as `read_judgment` gives it, YYYY-MM-DD) — read one of the candidates by `doc_id`, or call again with `case_category`; do not retry unchanged. A number that is only one kind of case is read as before, and so is a `doc_id`.

A judgment the source has not collected answers `NOT_FOUND` with `detail` `judgment_not_in_source` and a `reason` of 來源未收錄此裁判：<the case asked for>（不代表不存在；較早年度的裁判多未收錄）. It does not mean the judgment does not exist or that the citation is wrong: many judgments of earlier years are not collected. `case_category` given and no judgment of that kind collected answers the same.

**Only the court asked for is read** (台 and 臺 alike: 台灣高等法院 is 臺灣高等法院). When the source has the case number only at other courts — 臺灣高等法院 112年度上字第100號 is at its 臺中 and 高雄 branches, not at 臺灣高等法院 itself — no judgment is opened: the answer is `NOT_FOUND` with `detail` `judgment_not_in_source`, and `context.candidates` lists those other courts' judgments, in the same shape as above, for the caller to choose from by `doc_id`. They are not the judgment asked for. With no other court's either, there is no `candidates`. When the court asked for has the number, other courts' are left out.

`case_history`, when the source has it: the case's other instances — `upper` (the courts that heard the case after this judgment) and `lower` (those before it), each `{citation_text, court_level, decision_date, disposition, doc_id}` — and `same_case` (every document of the case). No `upper` does not mean the case is final: a newer appeal may not be published yet.

### Live description (verbatim)

```text
Read one judgment's original text, a page at a time: the 主文 (disposition) and the text from the start, from offset, or from around
    (a passage_at from search_judgments). next_offset is not null when more follows — pass it as offset to read on. Identify the judgment
    by doc_id (from search_judgments or search_interpretations), or by court and case_number (e.g. 最高法院 and 112年度台上字第123號;
    司法院 and 釋字第380號; 憲法法庭 and 111年憲判字第8號). A 釋字 or 憲判字 also carries its change status (standing, changed_by,
    supplemented_by, changes; see search_interpretations) and source. case_history, when the source has it, is the case's other
    instances: upper (the courts that heard the case after this judgment) and lower (those before it), each with citation_text,
    court_level, decision_date, doc_id and disposition — what the higher court did with the lower one: dismissed (the appeal was
    dismissed; the lower judgment stands), reversed (set aside, not remanded, nothing of it left), partly_reversed (set aside in
    part, the rest dismissed), reversed_remanded (set aside and sent back), first_instance_like (the holding reads like a first
    instance's; its effect on the lower judgment is not read), other (none of these), no_holding (no 主文 found) — and same_case
    (every document of the case); no upper does not mean the case is legally final (確定) — a newer appeal may not be published yet. The same court and case number can be both a 民事 and a 刑事 case (最高法院's
    台上字 is both): give case_category to read that one; without it, a number that is more than one kind of case is not guessed —
    the error lists the candidates (doc_id, court, case_category, title, decision_date) to read one by doc_id. Only the court asked
    for is read (台 and 臺 alike): when the source has the number only at other courts, the answer is NOT_FOUND with those as
    candidates, never another court's judgment. Synchronous: no job, no charge.

    Args:
        doc_id: The judgment's doc_id.
        court: The court, with case_number, when there is no doc_id.
        case_number: The case number, with court.
        case_category: With court and case_number, only that kind of case: 民事, 刑事 or 行政.
        around: Start from this passage position (search_judgments' passage_at). Not with offset.
        offset: Start from this character; the previous page's next_offset.
        max_chars: At most this many characters of text, 200–3000 (default 3000).

    Errors: NOT_FOUND (detail judgment_not_in_source: the source has not collected that judgment — which does not mean it does not
    exist; candidates when other courts have the same number), INVALID_ARGUMENT (neither doc_id nor court + case_number, around with offset, a bad number or case_category; detail
    judgment_case_category_ambiguous: the number is more than one kind of case, with candidates), RETRIEVAL_FAILED (the source failed).
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "doc_id": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Doc Id"
    },
    "court": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Court"
    },
    "case_number": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Case Number"
    },
    "case_category": {
      "anyOf": [
        {
          "enum": [
            "民事",
            "刑事",
            "行政"
          ],
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Case Category"
    },
    "around": {
      "anyOf": [
        {
          "type": "integer"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Around"
    },
    "offset": {
      "anyOf": [
        {
          "type": "integer"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Offset"
    },
    "max_chars": {
      "default": 3000,
      "title": "Max Chars",
      "type": "integer"
    }
  },
  "title": "read_judgmentArguments",
  "type": "object"
}
```

## `check_citations`

Check the citations in a brief, an opinion, a contract or any text: every statute article and judgment it cites, each once. Give `text` (up to 200,000 characters) or `file_ref` (a `.docx`, `.pdf` or `.doc` from [`/upload`](#uploading-a-document-upload); the ref is spent), not both. Synchronous: no job, no model, no charge. Only act names, article numbers and case numbers are looked up; the text itself is not sent anywhere else.

**What it checks, and what it does not.** It says only whether each citation is found, whether an article text quoted at the citation is the current article's, and the act's last amendment date. It does not judge whether the article applies, or whether a judgment is cited for what it actually holds — *found does not mean used correctly*. A judgment that is not found may simply not be collected by the source (many judgments of earlier years are not), so it is reported as 來源未收錄或字號有誤, never as "does not exist". A quoted text that differs from the current article is reported as 和現行條文不同, not as an error: a document may quote the wording before an amendment.

**Reading citations.** Statutes: 「民法第184條第1項」「勞動基準法第10條之1」「第一百八十四條之一」; a short or former name is read as the act (勞基法 → 勞動基準法, 個資法施行細則 → 個人資料保護法施行細則), and 同法 / 該法 as the act cited just before; 「民法第354條、第359條」 is two articles of 民法. A law name that is not an act's full, short or former name is `unknown_law`. Judgments: 「最高法院110年度台上字第1432號」 (with 民事 / 刑事 / 行政 when written after the number), 釋字, 憲判字. A citation that cannot be read (for example 同法 with no act before it, or 本法) is listed in `unparsed`.

| Field | Meaning |
|---|---|
| `statutes[]` | `law` (the act), `law_as_written`, `article`, `article_key` (pass `law` and `article_key` to [`get_article`](#get_article)), `refs` (as written), `status` / `status_text`: `found` 存在 · `no_such_article` 法規存在但無此條 · `unknown_law` 查無此法規名稱 · `deleted` 條文已刪除 · `not_checked` 未完成查詢; `law_status`, `law_amended_on` (the act's last amendment date — there is no date per article), `law_url`, `article_url`, and `quotes[]`. |
| `quotes[]` | Each article text the document quotes right after the citation (「…第1項規定：「…」」): `status` `matches` 一致 (the current article contains it — punctuation, spaces and width aside; a part counts; ellipses allowed) or `differs` 和現行條文不同 (with `current_text`). No quote: `quotes` is `[]` (無引文). |
| `judgments[]` | `court`, `case_number`, `case_category`, `refs`, `status` / `status_text`: `found` 查得到 (`doc_id`, `title`, `decision_date`, `url`; read it with [`read_judgment`](#read_judgment)) · `not_in_source` 來源未收錄或字號有誤 · `multiple` 同號多件 (`candidates`, e.g. a 民事 and a 刑事 case under one number) · `not_checked`; and `cited_by_count` (judgments citing that number, counted even when the source has not collected it). |
| `unparsed[]` | `ref`, `reason`, `status_text` 無法解析. |
| `counts` | Per status, as `get_job` shows them for a review or draft (below). |
| `complete` | `false` when a lookup did not answer: those citations are `not_checked`; every other one is answered. |

A finished review and a finished draft carry the same check of what they delivered — the review's memo and revised contract, the drafted contract — as the artifact `citations` ([`get_artifact`](#get_artifact)) and its counts as `get_job` → `citations`. Jobs completed before 2026-11-03 have none (`NOT_FOUND`, detail `job_has_no_citations`).

Example (one entry of each list, live 2026-11-03; `counts` of the whole answer):

```json
{"ok": true, "version": 1, "complete": true,
 "statutes": [{"law": "民法", "law_as_written": ["民法"], "article_key": "184", "refs": ["第184條第1項"], "in": ["text"], "article": "第184條", "law_status": "in-force", "law_amended_on": "2026-08-17", "law_url": "https://law.moj.gov.tw/LawClass/LawAll.aspx?pcode=B0000001", "status": "found", "status_text": "存在", "article_url": "https://law.moj.gov.tw/LawClass/LawSingle.aspx?pcode=B0000001&flno=184", "id": "ch-law:B0000001:art:184", "quotes": [{"quote": "因故意或過失，不法侵害他人之權利者，負損害賠償責任。", "status": "matches", "status_text": "一致"}]}],
 "judgments": [{"court": "最高法院", "case_number": "49年台上字第1730號", "case_category": null, "refs": ["最高法院49年台上字第1730號"], "in": ["text"], "cited_by_count": 617, "status": "not_in_source", "status_text": "來源未收錄或字號有誤"}],
 "unparsed": [],
 "counts": {"complete": true, "statutes": {"found": 5, "no_such_article": 1, "unknown_law": 1, "deleted": 1, "not_checked": 0}, "quotes": {"matches": 1, "differs": 1, "none": 4}, "judgments": {"found": 2, "not_in_source": 2, "multiple": 0, "not_checked": 0}, "unparsed": 0}}
```

### Live description (verbatim)

```text
Check the citations in a brief, an opinion, a contract or any text: every statute article and judgment it cites, each once.

    statutes[]: law (the act; a short or former name is read as the act, 同法 / 該法 as the act cited before it), law_as_written,
    article and article_key (pass law and article_key to get_article), refs (as written), status — found (存在) · no_such_article
    (法規存在但無此條) · unknown_law (查無此法規名稱) · deleted (條文已刪除) · not_checked (the lookup did not answer) — with
    status_text, law_status, law_amended_on (the act's last amendment date; there is no date per article), article_url, and
    quotes[]: each article text the document quotes right after the citation (「…規定：「…」」), status matches (一致: the current
    article contains it, punctuation, spaces and width aside; a part counts, ellipses allowed) or differs (和現行條文不同, with
    current_text). A difference is not an error: a document may quote the wording before an amendment. A citation with no quote has
    quotes [] (無引文).
    judgments[]: court, case_number, case_category, refs, status — found (查得到: doc_id, title, decision_date, url; read it with
    read_judgment) · not_in_source (來源未收錄或字號有誤: the source has not collected it — many judgments of earlier years are not —
    or the number is wrong; never "does not exist") · multiple (同號多件: candidates, e.g. a 民事 and a 刑事 case under one number) ·
    not_checked — and cited_by_count (judgments citing that number, counted even when the source has not collected it).
    unparsed[]: citations that cannot be read (無法解析), with the reason — e.g. 同法 with no act before it.
    counts: per status. complete false when a lookup did not answer (those citations are not_checked).

    It checks only whether a citation is found, whether a quoted text is the current article's, and the amendment date — never
    whether the article applies or the judgment says what it is cited for: found does not mean used correctly. Synchronous: no job,
    no model, no charge.

    Args:
        text: The text to check (up to 200,000 characters). Give text or file_ref, not both.
        file_ref: An uploaded document (.docx, .pdf or .doc) by its file_ref from the upload route; the ref is spent.

    Errors: INVALID_ARGUMENT (neither or both given, text too long, or a document with no readable text), FILE_REF_NOT_USABLE,
    UPSTREAM_ERROR / UPSTREAM_UNREACHABLE (the service failed).
    
```

### Exact input schema (verbatim)

```json
{
  "properties": {
    "text": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "Text"
    },
    "file_ref": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": null,
      "title": "File Ref"
    }
  },
  "title": "check_citationsArguments",
  "type": "object"
}
```
