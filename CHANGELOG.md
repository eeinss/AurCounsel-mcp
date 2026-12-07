# Changelog

All notable changes to the public AurCounsel MCP interface documentation will be recorded here.

The format is inspired by Keep a Changelog. Version numbers in this repository describe the **public documentation/interface contract**, not private backend release identifiers.

## [0.1.0] - Unreleased

### 2026-12-07 — `apply_supplement`

#### Added

- `apply_supplement(job_id, items?, revision_author?)`: a completed review's attached supplemental findings (all, or the chosen item numbers) put into the revised contract as tracked changes, delivered as a new review job; the original review is unchanged.

### 2026-12-07 — OCR punctuation corrections apart; English word gaps; existing-revision assessment with the type's 應記載及不得記載事項

#### Added

- `revised_docx`: on a scanned page, punctuation-only corrections are tracked changes by **辨識修正** / **OCR correction**, styled apart in `redline`.
- `existing_revisions=evaluate` with such a `review_type`: the authority's text is given to the assessment; a conflicting change is recommended for rejection, naming the point.

#### Changed

- A space added or removed between two English letters is a tracked change in `revised_docx`.

### 2026-12-07 — `review_contract` `existing_revisions`

#### Added

- `review_contract` `existing_revisions` (optional): `accepted` (the default; as before) or `evaluate` — each tracked change already in the upload is listed (type, author, date, clause, text deleted / inserted) and assessed for the represented party (effect, recommendation accept / reject / accept with changes, reason, suggested wording), as a 既有修訂 section in `review_comments` / `memo` and `findings.existing_revisions`. At most 40 are assessed; formatting changes, moves and changes in tables are counted, not assessed. The Word deliverables are unchanged.

### 2026-12-07 — the `medium` level can be closed; `capabilities.fast_legal`

#### Added

- While the `medium` level is not open, `get_capabilities` lists only `high` and `large` for each open capability, with `default_model` `null`; a call that asks for `medium` or omits the level is refused with `PERMISSION_DENIED` (`context.model` `"medium"`) before any job — never moved to a charged level. Jobs already running finish.
- `get_capabilities` lists `capabilities.fast_legal` (the levels `fast_legal` accepts now); `fast_legal` refuses a level that is not open with `PERMISSION_DENIED` before anything is sent.

### 2026-11-22 — review `redline` as one page; `original` with the upload's tracked changes; `clean_docx`

#### Added

- Review artifact `clean_docx`: `revised_docx` with every tracked change accepted (the upload's and this review's), no revision marks; numbering, formatting, tables and comments kept. Reviews completed before it existed list it as not ready (`review_has_no_clean_docx`).

#### Changed

- `redline` is now `revised_docx` itself shown as one continuous page, as Word shows its tracked changes: this review's changes and the upload's own are styled apart, each with author and date; whole words are replaced as in the Word document; automatic clause numbers are shown.
- `original` shows the upload's own tracked changes when it has any, with a note that the review read the text with them accepted. Without tracked changes it is as before.

### 2026-11-22 — `revised_docx`: Word automatic numbering

#### Fixed

- In a contract numbered by Word's automatic numbering (1. / 1.1 / (a)), `revised_docx` no longer types the clause number in front of the text (which showed as 「1.1 1.1 …」) or marks it as a change; a clause with no other change has no tracked change. A clause the review adds takes the document's automatic numbering at the matching level; if the document has no numbering of that form, the clause is added as written.

### 2026-11-22 — `revise_contract` default author

#### Changed

- `revise_contract` without `revision_author`: the tracked changes in `redline_docx` are authored **AurCounsel**, as `review_contract`'s `revised_docx`.

### 2026-11-22 — `revised_docx`: changes inside the other side's insertions

#### Changed

- When a review changes text the other side inserted (their tracked insertion), the whole insertion is deleted and the new text inserted next to it, instead of pieces interleaved inside it: if they reject their own insertion, the paragraph still reads.
- A change never cuts an English word or a number in two; it replaces the whole word or number. Chinese text is still marked character by character.

### 2026-11-22 — `review_contract` `revision_author`

#### Added

- `review_contract` `revision_author` (optional): the author name of this review's tracked changes in `revised_docx` (for example the user's or the firm's name). Leading and trailing spaces are removed; 1 to 64 characters, no line break, tab or other control / invisible formatting character, otherwise `INVALID_INPUT` (`context.field: "revision_author"`) before a job is created. Not sent: the author is **AurCounsel**, as before. The upload's own tracked changes keep their author and date; a name equal to one of their authors cannot be told apart from it by author.
- `revise_contract` takes the same `revision_author` for `redline_docx`.

### 2026-11-21 — reviews complete sooner; `get_job` `supplement`

#### Added

- `get_job` `supplement` on a completed review: `pending` (a supplemental check is still running; the `memo` and `review_comments` downloaded now do not have its findings yet), `attached` (they include them — download again if fetched while `pending`), `none` (nothing to add), `failed` (the check did not finish; the delivered review stands). Null for other jobs, while a review runs, and for earlier reviews. Clients that do not read it are unaffected.

#### Changed

- A review is `completed` as soon as its main review is delivered; the supplemental check runs after it and adds its findings to the same `memo` and `review_comments`. The revised contract does not change.
- A `high` / `large` review's `cost` is settled once `supplement` is no longer `pending` (`cost_status` `not_final` until then); the amount covers the whole review as before.

### 2026-11-08 — 國外個別旅遊 guidance updated; complete drafts no longer reported as unfinished

#### Changed

- 國外個別旅遊 (`fit_overseas`): the minimum-content guidance now states that the announced cancellation compensation is the cap on what the traveller pays; the draft no longer lets the travel agency claim actual losses above it.

#### Fixed

- A complete draft whose last line is a signature-field label, a closing such as 謹訂, a fill-in row, a ※ note, a checkbox line or a signer label (for example 業者: or 本公司:) is no longer reported as unfinished. A draft that really stops mid-sentence is still reported as unfinished.

### 2026-11-08 — 39 contract types added to the Draft contract types

#### Added

Every Draft level drafts these with minimum-content guidance, each for the business. They are the standard-form contracts with an official notice of mandatory and prohibited terms:

- 個別旅客訂房契約 (`hotel_booking`)
- 國外個別旅遊契約 (`fit_overseas`)
- 國內個別旅遊契約 (`fit_domestic`)
- 簡易型一日遊國內旅遊契約 (`day_tour`)
- 郵輪國外旅遊契約 (`cruise_tour`)
- 海外旅遊學習契約 (`study_tour`)
- 藝文表演票券契約 (`perf_ticket`)
- 藝文展覽票券契約 (`exhibit_ticket`)
- 運動賽事票券契約 (`sports_ticket`)
- 觀光遊樂業遊樂服務契約 (`amusement_park`)
- 代客駕車服務契約 (`valet_driving`)
- 一般護理之家入住契約 (`general_nursing_home`)
- 以通訊交易方式訂定之食品或餐飲服務契約 (`food_mail_order`)
- 零售業販售福袋契約 (`lucky_bag`)
- 網路連線遊戲服務契約 (`online_game`)
- 線上遊戲點數(卡)契約 (`game_points`)
- 即時通訊軟體服務契約 (`im_service`)
- 第三方支付服務契約 (`third_party_payment`)
- 信用卡契約 (`credit_card`)
- 金融卡約定條款 (`debit_card`)
- 個人網路銀行業務服務契約 (`online_banking`)
- 保管箱出租契約 (`safe_deposit`)
- 消費性無擔保貸款契約 (`unsecured_loan`)
- 個人購屋貸款契約 (`home_loan`)
- 個人購車貸款契約 (`car_loan`)
- 電子支付機構業務契約 (`e_payment`)
- 自用汽車保險契約 (`auto_insurance`)
- 家用天然氣供氣契約 (`natural_gas`)
- 家用液化石油氣供氣契約 (`lpg_supply`)
- 有線廣播電視服務契約 (`cable_tv`)
- 國內線航空乘客運送契約 (`domestic_flight`)
- 鐵路旅客運送契約 (`rail_passenger`)
- 公路汽車客運業旅客運送契約 (`intercity_bus`)
- 市區汽車客運業旅客運送契約 (`city_bus`)
- 國內固定航線載客船舶乘客運送契約 (`ferry`)
- 郵輪船票服務契約 (`cruise_ticket`)
- 自由氣球乘客載運契約 (`hot_air_balloon`)
- 公路(市區)汽車客運業無記名票證契約 (`bus_stored_ticket`)
- 汽車駕駛訓練契約 (`driving_school`)

Notes on routing: payment, banking and car-insurance types are chosen by the main title only, so a contract that mentions a credit card or insurance in its parentheses keeps its own type. A ticket naming more than one kind of event, a contract naming both third-party payment and electronic payment, compulsory motor liability insurance, international flights, metro rail and yachts take no contract-type guidance. 汽車駕駛訓練 (`driving_school`) now has guidance; motorcycle driving lessons do not.

### 2026-11-08 — nine contract types added to the Draft contract types

#### Added

Every Draft level drafts these with minimum-content guidance, each for the business:

- 海外留學 (`study_abroad`): an overseas study-abroad service contract. Study tours (遊學) are not this type.
- 移民服務 (`immigration_service`): an immigration-agency service contract (investment, skilled, family, start-up or retirement immigration). Visa-only errands are not this type.
- 交友媒合 (`dating_service`): a dating or matchmaking service contract. Cross-border marriage brokerage is not this type.
- 網際網路教學 (`online_tutoring`): an online teaching service contract.
- 臍帶血保存 (`cord_blood`): a cord-blood storage service contract.
- 電器買賣 (`appliance_sale`): the sale of household appliances, installation and warranty included. Appliance rental is not this type.
- 遊覽車租賃 (`coach_rental`): the charter of a coach with driver, including shuttle charters for events.
- 自行車租賃 (`bicycle_rental`): a bicycle rental contract. Public bike-share membership terms are not this type.
- 骨灰(骸)存放單位使用權買賣 (`columbarium`): the sale of the right to use a columbarium niche. Brokered (consignment) sales are not this type.

### 2026-11-08 — ten contract types added to the Draft contract types

#### Added

Every Draft level drafts these with minimum-content guidance, each for the business:

- 成屋買賣 (`home_sale`): the sale of a completed home, land and building included. A pre-sale home stays 預售屋買賣.
- 住宅轉租(包租) (`res_sublease`): a master lessor's sublease of a home. A commercial sublease is not this type.
- 租賃住宅委託管理(代管) (`rental_mgmt`): a landlord's contract with a rental-housing manager. Building management and property-sale mandates are not this type.
- 預售停車位買賣 (`presale_parking`): the separate sale of a pre-sale parking space, including one in a pre-sale building.
- 社區式長期照顧服務 (`ltc_community`): community-based long-term care — day care, small multi-function services, group homes.
- 居家式長期照顧服務 (`ltc_home`): home-based long-term care. Home childcare and the employment of a foreign caregiver are not this type.
- 安養 (`elder_residence`): a residence contract with a senior-housing institution (安養).
- 養護(長期照護) (`nursing_care`): a residence contract with an elderly nursing-care institution (養護, 長期照護). A nursing home (護理之家) is not this type.
- 國外旅遊 (`tour_overseas`): an overseas group tour. Individual travel, free travel, cruises and study tours are not this type.
- 國內旅遊 (`tour_domestic`): a domestic group tour. Individual travel and one-day tours are not this type.

#### Changed

- A 房屋租賃 contract type that names a shop, office, factory, warehouse or mall — for example 房屋租賃契約(店面) — is drafted as 商業用不動產租賃; a plain 房屋租賃契約 stays 住宅租賃.

### 2026-11-08 — two contract types added to the Draft contract types

#### Added

Every Draft level drafts these with minimum-content guidance:

- 托嬰中心收托 (`infant_care`): an infant-care centre's childcare contract, for the centre. Home-based childcare, nannies and kindergartens are not this type.
- 商業用不動產租賃 (`commercial_lease`): a lease of a shop, office, factory, warehouse or shopping-mall floor, for the lessor. Residential leases stay 住宅租賃; master leases, subleases, property management, land, equipment and short venue rentals are not this type.

### 2026-11-07 — eight consumer contract types added to the Draft contract types

#### Added

Every Draft level drafts these with minimum-content guidance, each for the business:

- 殯葬服務 (`funeral`): a funeral service contract for a death that has occurred (治喪, 殯葬禮儀). A pre-need contract is 生前殯葬服務; a columbarium niche is not this type.
- 生前殯葬服務 (`preneed_funeral`): a pre-need funeral contract (生前契約).
- 長照住宿機構 (`ltc_residential`): a residence contract with a residential long-term-care institution. Home-based, community-based and day care, nursing homes and senior housing are not this type; software for long-term care stays 醫療軟體開發.
- 兒童課後照顧 (`after_school`): an after-school care contract (課後照顧, 安親班).
- 訂席・外燴(辦桌) (`banquet`): a restaurant booking or catering contract for a banquet (訂席, 外燴, 辦桌, 婚宴). A wedding photography package stays 婚紗攝影服務; a venue rental is not this type.
- 停車場租用 (`parking`): the use of a parking lot, by the hour or monthly. The sale of a parking space, land leases and parking-lot management are not this type.
- 機車租賃 (`scooter_rental`): a motorcycle or scooter rental contract, short or long term. A motorcycle sale, instalments and repairs are not this type.
- 搬家貨運 (`moving`): a moving contract, including its quotation.

### 2026-11-07 — 會計師委任 recognised by the engagement, not by 會計師 alone

#### Fixed

- A `contract_type` that only mentions 會計師 — for example an equipment lease to an accounting firm — is no longer drafted with the 會計師委任 guidance. 會計師委任 needs a word of the engagement as well (委任, 簽證, 查核, 核閱, 審計, 稅務, 記帳, 財務報告, 顧問, 專業服務 …); 會計師委任契約 and similar names are drafted as before.

### 2026-11-07 — nine consumer contract types added to the Draft contract types

#### Added

Every Draft level drafts these with minimum-content guidance, each for the business:

- 健身中心會員 (`gym`): a gym membership contract. A personal-trainer course is 健身教練服務, not this type.
- 健身教練服務 (`fitness_trainer`): a fitness-trainer course contract (健身教練, 私人教練, 教練課程), including one held in a gym. A driving course is not this type.
- 瘦身美容 (`slimming`): a slimming or body-shaping service contract (瘦身, 減重, 體態雕塑), including products sold with it; medical aesthetics are not this type.
- 汽車買賣 (`new_car`): the sale of a new car by a dealer, cash or in instalments. A used car stays 中古汽車買賣; a motorcycle is not this type.
- 汽車維修 (`car_repair`): a car repair or servicing contract (維修, 保養, 鈑金, 烤漆); a motorcycle is not this type.
- 小客車租賃 (`car_rental`): a car rental contract, short or long term; a finance lease, a coach and a motorcycle are not this type.
- 洗衣 (`laundry`): the terms of a laundry receipt or a laundry service. A laundromat franchise stays 加盟.
- 犬貓美容服務 (`pet_grooming`): a dog or cat grooming contract, including a grooming and boarding package.
- 產後護理及坐月子 (`postpartum_care`): a postpartum care centre's residence and care contract.

#### Changed

- 美容服務 no longer takes a contract type that names 瘦身美容 or 犬貓美容; those are drafted as 瘦身美容 and 犬貓美容服務.

### 2026-11-07 — 預售屋買賣 added to the Draft contract types

#### Added

- 預售屋買賣 (`presale`): the sale of a pre-sale house (預售屋, including a pre-sale townhouse or apartment and the parking space and loan terms that come with it), representing the seller (the developer). A `contract_type` such as 預售屋買賣契約 or 預售透天住宅買賣契約 is drafted with this type's minimum-content guidance at every Draft level. A separate parking-space sale, a completed house (成屋), a consignment or brokerage listing are not this type.

### 2026-11-06 — 保證, 短期補習班補習服務, 美容服務, 婚紗攝影服務 and 中古汽車買賣 added to the Draft contract types

#### Added

- 保證 (`suretyship`): a guarantee of a credit or trade debt by a person (保證契約, 連帶保證, 保證書), representing the creditor. A personnel guarantee stays 人事保證; a performance bond, a deposit and a warranty are not this type.
- 短期補習班補習服務 (`cram_school`): a short-term cram school's tutoring contract with a student, representing the school.
- 美容服務 (`beauty`): a beauty or body-care service contract with a consumer, including continuing courses and the products sold with them, representing the business. Medical aesthetics, clinics, medical treatment and slimming services are not this type.
- 婚紗攝影服務 (`wedding_photo`): a wedding photography service contract with a consumer, representing the studio.
- 中古汽車買賣 (`used_car`): the sale of a used car by a dealer to a buyer, representing the dealer; a motorcycle is not this type.
- Every Draft level drafts these with minimum-content guidance. 加盟合同 is now recognised as 加盟.

### 2026-11-06 — 查核中 after drafting; simplified contract-type names

#### Changed

- Once a draft is written, `progress.text` shows 查核中:核對法條引用與標記 while its citations are checked and the files are assembled (`progress.fraction` at least 0.90), instead of staying on the last clause written.
- A `contract_type` written in Simplified Chinese (for example 最高限额抵押权设定合同, 住宅租赁合同, 人事保证合同) is drafted with the same minimum-content guidance as its Traditional form. A Traditional `contract_type` is handled exactly as before.

### 2026-11-06 — drafting and comparing report progress while they run

#### Changed

- `draft_contract` and `compare_contracts` jobs no longer hold one `progress` value while the text is written. `progress.text` and the job's events show 思考中…(已 N 分 N 秒) before the text starts, then 撰寫中:已寫到第 N 條 (a document: 撰寫中:已寫 N 字; a comparison: 撰寫比較結果:已寫 N 字), updated about every 5 seconds; `progress.fraction` rises from 0.30 to at most 0.90 (comparing: 0.20 to 0.80) and never decreases. A `medium` draft usually takes about 5–11 minutes. The prompts, outputs and charges are unchanged.

### 2026-11-06 — 加盟 and 個人資料蒐集同意書 added to the Draft contract types; mortgage and consent forms with a described business

#### Added

- 加盟 (`franchise`): a franchise agreement — the franchisor licenses its trademark or know-how and assists the franchisee's business for a fee, including a letter of intent stage — representing the franchisor. It is recognised by its contract wording (加盟契約, 加盟合約, 加盟協議, 加盟意向書, 加盟授權, 特許經營), not by 加盟 alone, so another contract that mentions a franchised shop keeps its own type. A distribution, a sales agency and a shop lease on its own are not this type.
- 個人資料蒐集同意書 (`pd_consent`): a notice and consent form for collecting, processing and using personal data from members, customers or students, representing the collector. Employee data, a public authority and outsourced processing between businesses are not this type.
- Every Draft level drafts these with minimum-content guidance.

#### Changed

- 不動產最高限額抵押權設定 and 個人資料蒐集同意書 are recognised by the main title: a contract type such as 最高限額抵押權設定契約(擔保借款) or 會員個人資料告知暨同意書(電商), whose parentheses describe the secured debt or the business served, is drafted as that type. Before, such a description could leave the contract without type guidance or give it the guidance of the type the parentheses named.

### 2026-11-06 — 商品(服務)禮券, 網路交易購物條款 and 人事保證 added to the Draft contract types; 條款-titled drafts delivered whole

#### Added

- 商品(服務)禮券 (`gift_voucher`): the terms of use of a voucher or stored-value card a business sells for value (paper, magnetic or chip card, or electronic), representing the issuer. Electronic tickets, electronic-payment stored value, membership points, discount coupons and free gift coupons are not this type.
- 網路交易購物條款 (`online_sale`): the shopping terms of a business's own website, app or online shop selling goods to consumers by distance contract, representing the business. A 買賣 contract named with the online channel (網路, 網購, 電商, 線上, 通訊交易, 官網) is drafted as this type. A platform's shop-opening, listing or onboarding terms with merchants and subscription or digital-content terms are not this type.
- 人事保證 (`personnel_guarantee`): a personnel guarantee under the Civil Code, where a guarantor answers to the employer for the employee's damages from their duties, representing the employer. A guarantee of an ordinary debt, a deposit and a promissory note are not this type; a contract type that also names another type (for example 僱傭契約及人事保證) is drafted without type guidance.
- Every Draft level drafts these with minimum-content guidance.

#### Fixed

- A draft whose title ends in 條款 (terms of use, shopping terms), or whose closing notes or chapter headings mention 契約, could fail as empty or be delivered without its first chapters. The contract now starts at its own title.

### 2026-11-06 — 住宅租賃 added to the Draft contract types; building sales no longer use the movable-sale guidance

#### Added

- 住宅租賃 (`residential_lease`): a residential lease between landlord and tenant for living in, 30 days or longer, representing the landlord. Every Draft level drafts it with minimum-content guidance. A master lease (包租), sublease (轉租), property management (代管), a shop, office, factory or warehouse lease, a short stay, land or a parking space let on its own, and a lease of movables are not this type.

#### Changed

- A sale whose contract type names an existing building — 成屋, 透天, 公寓, 大樓 or 住宅 (for example 成屋買賣契約, 透天厝買賣契約) — is no longer drafted with the 動產買賣(採購 / 供貨) guidance; it is drafted without type guidance, as 不動產 / 房屋 / 房地 sales already were. A contract type that only mentions 住宅 alongside a movable (for example 住宅設備買賣) is drafted the same way.

### 2026-11-06 — 不動產最高限額抵押權設定 added to the Draft contract types

#### Added

- 不動產最高限額抵押權設定 (`max_mortgage`): a contract creating a maximum-amount mortgage (最高限額抵押權) over real property, the mortgagor being the debtor or a third party, representing the mortgagee. Every Draft level drafts it with minimum-content guidance. An ordinary mortgage (抵押權設定 without 最高限額), a chattel mortgage or other chattel security, a pledge (質權) and the underlying credit agreement are not this type.

### 2026-11-05 — two failure codes

#### Added

- `get_job` `failure.error_code` `INPUT_TOO_LONG`: a `compare_contracts` job whose two documents together are longer than the level reads at once fails before any model is called, with `input_tokens`, `limit_tokens` and `fits_levels` (other levels known to hold them; empty when none is known). Before, such a job could fail as `JOB_FAILED`.
- `DRAFT_UNFINISHED`: a `draft_contract` job whose draft stopped mid-sentence (not delivered; submit again). Other failures stay `JOB_FAILED`.

### 2026-11-05 — compare_contracts opens; documents are written whole

#### Added

- `compare_contracts` is open at every level (`medium`, `high`, `large`; `high` and `large` are charged by usage, as `review_contract` is). It reads both documents whole and lists every substantive difference — the clause, what each version says, its effect and a recommendation — then an overall opinion (`compare_synthesis` / `compare_memo`); `compare_redline` shows the paragraph-level changes. New optional `represented_party`: the effects and recommendations are for that party; omitted or neutral, for both sides. Two documents together too long for the level fail the job with a message saying so. The job's steps are now 解析兩份文件 → 比較兩份合約全文 → 產生比對文件.

#### Changed

- `draft_contract` with a `doc_type` (聲請書, 起訴狀, 答辯狀, 存證信函, 律師函 …, given as examples): the document is written whole; a fact the request does not give — case number, party, address, date, amount, evidence — stays a `[待補]` mark in it, so a document is `drafted` or `declined`, never `needs_input`. `party_a` / `party_b` names are used in it. Its statutes and judgments are looked up like a contract's (`citations`); for Taiwan the drafting is given candidate statutes as reference.

### 2026-11-04 — 不動產委託銷售 and 住宅租賃 also read their official notice

#### Changed

- `review_contract` `review_type` 不動產委託銷售 (every level, both parties): the review now also reads the competent authority's 不動產委託銷售定型化契約應記載及不得記載事項. 住宅租賃 (both parties): the review reads the 住宅租賃定型化契約應記載及不得記載事項 at level medium only; at high and large it is unchanged. Their topic checklist review is unchanged.

### 2026-11-04 — two review types also read their official notice

#### Changed

- `review_contract` `review_type` 國外團體旅遊 and 搬家服務 (every level, both parties): the review now also reads the competent authority's 應記載及不得記載事項 for that kind of contract (國外旅遊 / 搬家貨運), as the consumer types do. Their topic checklist review is unchanged. 住宅租賃 and 不動產委託銷售 are unchanged.

### 2026-11-03 — case status wording; two more short names

#### Changed

- `search_judgments` `case_status` and `read_judgment` `case_history` `disposition`: each value is now described as the source defines it. `final` is the database's last judgment of the case — **not** that the judgment is legally final (確定). `affirmed`, `reversed`, `remanded`, `reviewed`, `same_case` (the strongest outcome when reviewed more than once: reversed > remanded > affirmed > reviewed); `disposition` `dismissed`, `reversed`, `partly_reversed`, `reversed_remanded`, `first_instance_like`, `other`, `no_holding`. Fields and values are unchanged.
- Act names: 廢清法 (廢棄物清理法) and 租賃專法 (租賃住宅市場發展及管理條例) are now read as those acts by `get_article`, `get_laws`, `search_statutes` and `check_citations`.

### 2026-11-03 — citation check

#### Added

- `check_citations`: the statute articles and judgments a text or an uploaded document cites, each looked up once — a statute is found (存在), no such article (法規存在但無此條), unknown law (查無此法規名稱) or deleted (條文已刪除), with the act's last amendment date and `article_key` for `get_article`; an article text quoted at the citation matches the current article (一致) or differs from it (和現行條文不同, with the current text); a judgment is found (with its link), not in the source (來源未收錄或字號有誤) or one of several under the same number (同號多件, with candidates). Synchronous; no job, no model, no charge.
- Every new review and draft (every level) carries the same check of what it delivered as the artifact `citations`, and `get_job` → `citations` has its counts. Jobs completed before this have none (`NOT_FOUND`, detail `job_has_no_citations`). Reviews and drafts themselves are unchanged, and they complete even when the check cannot run (the artifact then says it is not complete).

#### Limits

- It checks only whether a citation is found, whether a quoted text is the current article's, and the amendment date. It does not judge whether the article applies or whether a judgment is cited for what it holds: found does not mean used correctly.
- A judgment not found may not be collected by the source (many judgments of earlier years are not); it is never reported as not existing.
- A quoted text that differs from the current article may be the wording before an amendment; it is not reported as an error.
- The amendment date is the act's; there is no date per article.

### 2026-11-03 — 住宅轉租 parties

#### Changed

- `review_contract` `review_type` 住宅轉租: the two parties are now 承租人 / 包租業, as the notice names them (包租業 was listed as 出租人, which in that notice is the original landlord). 出租人 is refused with INVALID_INPUT listing the accepted values.

### 2026-11-03 — review type descriptions

#### Added

- `get_capabilities` `review.review_types`: every entry now has `description`, one sentence in Traditional Chinese saying which contracts the type fits and how it differs from similar types (for example 生前殯葬服務（家用型） / （自用型）, or the travel types), to help choose `review_type`. Reviews themselves are unchanged.

### 2026-11-03 — 74 more consumer review types

#### Added

- `review_contract` `review_type`: 74 more consumer standard-form contract types (every level), one for each other notice of 應記載及不得記載事項 currently in force — for example 信用卡, 預售屋買賣, 成屋買賣, 小客車租賃, 美容, 托嬰中心, 郵輪船票. Each is reviewed with that notice; its two parties are named as the notice names them. `get_capabilities` `review.review_types` lists all 104 types with their parties; the `review_type` description now points there instead of listing them.

### 2026-11-02 — eight consumer review types

#### Added

- `review_contract` `review_type`: 健身中心, 短期補習班, 婚紗攝影服務, 新車買賣, 國內團體旅遊, 殯葬服務, 安養, 路外停車場租用 (every level). Each is reviewed with the competent authority's 應記載及不得記載事項 for that kind of contract. `get_capabilities` lists them under `review.review_types` with their two parties: 消費者 / 健身中心業者, 學生 / 短期補習班, 消費者 / 婚紗攝影業者, 買受人 / 出賣人, 旅客 / 旅行業者, 消費者 / 殯葬服務業者, 消費者 / 安養機構, 停車位租用人 / 停車場經營業者. 新車買賣 is the sale of a new car; another sale is 買賣.

### 2026-11-02 — drafts can ask first

#### Added

- `get_job` `draft.outcome` `needs_input`: the request lacks or contradicts what the contract needs (for example a total that does not match its instalments, or a date that does not exist), so nothing is drafted; `draft.questions` lists what to ask the user, the full reply is `draft_summary`. Submit again with the answers. A complete request is drafted as before.
- A contract whose sections are numbered 一、二、… instead of 第X條 (for example a consent form) is delivered as a contract.

### 2026-11-02 — draft language, declined drafts, blank subject

#### Added

- `draft_contract` `language` (contracts only, every level): `en` — the whole contract and its notes in English; `zh_en` — each clause in Chinese followed by its English. Omitted: as before (the jurisdiction's own script). `get_capabilities` lists the values under `draft.languages`. The type checklists behind the drafts were validated in Chinese only.
- `get_job` `draft` on a finished draft: `outcome` `drafted` or `declined`. A declined draft (the request should not be drafted, e.g. an unlawful transaction) is `completed`; `draft_summary` carries the reasons; `draft_html` / `draft_docx` are not ready and `get_artifact` answers `NOT_FOUND` `draft_not_drafted`.

#### Changed

- `draft_contract` refuses a `subject` with no text (only punctuation or spaces) with `INVALID_INPUT` (`field: "subject"`), before anything is sent.
- Every level drafts a contract the same way, from the request alone: no clauses or party header added by the system. A contract that stops mid-sentence fails instead of being delivered. A Taiwan draft is in Traditional script throughout. Tables in the request are Word tables in `draft_docx`.
- A review memo carries the review date and the notice 「本備忘由 AI 生成,為草稿,未經律師審核簽署。」; the letter-style date, addressee, closing and signature lines are no longer included.

### 2026-11-02 — every review's revised_docx has tracked changes

#### Changed

- `revised_docx` is now always the upload with this review's changes as tracked changes by AurCounsel, also when the upload has no tracked changes (it used to be a clean copy then); accept all ⇒ the revised contract, reject only AurCounsel's ⇒ the upload. A review that changes nothing returns the upload itself.
- `original` shows the upload with its own tracked changes accepted; the other side's deleted text is no longer shown as ordinary text.

### 2026-11-02 — reviews of a contract that already has tracked changes

#### Changed

- `revised_docx` of a review whose upload already has tracked changes keeps every one of them (author and date included) and adds this review's changes as tracked changes by the author AurCounsel: accept all ⇒ the revised contract; reject only AurCounsel's ⇒ the upload as it was. An upload without tracked changes is revised as before. `revised` shows the revised contract with every change accepted.

### 2026-11-02 — read_judgment reads only the court asked for

#### Changed

- `read_judgment` with `court` + `case_number` reads only that court's judgment (台 and 臺 alike). When the source has the number only at other courts, it no longer opens one of them: the answer is `NOT_FOUND` with `detail: "judgment_not_in_source"` and `candidates` listing those other courts' judgments.
- `candidates` (in both errors) carry `court`, and `decision_date` as `read_judgment` gives it (YYYY-MM-DD).

### 2026-11-02 — judgments: 民事 / 刑事 under one case number, doc_id in sources, 「未收錄」

#### Added

- `read_judgment` takes `case_category` (民事, 刑事 or 行政) with `court` + `case_number`. A case number that is more than one kind of case (最高法院's 台上字 is both 民事 and 刑事) is no longer resolved to the first match: without `case_category` the answer is `INVALID_ARGUMENT` with `detail: "judgment_case_category_ambiguous"` and `candidates` (`doc_id`, `case_category`, `title`, `decision_date`). A number that is one kind of case, and a `doc_id`, read as before.
- `findings`: each judgment carries `case_category` — 民事, 刑事 or 行政 when the text writes it right after the number, else `null`. `version` stays 2.
- `fast_legal` `sources`: each judgment carries `doc_id` (the one the job obtained; `null` when not retrieved and for earlier jobs) and `case_category`; `arguments` is `{doc_id}` when there is one.

#### Changed

- `read_judgment` for a judgment the source has not collected answers `NOT_FOUND` with `detail: "judgment_not_in_source"` and 來源未收錄此裁判（不代表不存在；較早年度的裁判多未收錄）, instead of 查無此判決. It does not mean the judgment does not exist.

### 2026-11-01 — findings version 2: judgments with their court

#### Changed

- `findings` is `version` 2. Each entry of an item's `judgments` is now `{court, case_number, ref}` instead of the case number as a string: `court` is the court written right before the case number, named as `read_judgment` takes it (`null` when none is written or it is ambiguous; a 釋字 is 司法院's, a 憲判字 憲法法庭's), so `read_judgment(court, case_number)` opens it. Findings already written were rebuilt in the new shape.

### 2026-11-01 — reviews without findings

#### Changed

- A completed review that has no `findings` no longer lists it as ready: `get_job` shows `findings` with `ready: false`, and `get_artifact(job_id, "findings")` answers `NOT_FOUND` with `detail: "review_has_no_findings"` — final, not to be retried. It used to answer `UPSTREAM_ERROR` (`artifact_missing_though_ready`), which reads as transient. Every other artifact is unchanged.

### 2026-11-01 — judgments: court-only search, citation counts, case history

#### Added

- `search_judgments` takes `court_only` (search only the court's own reasoning and 主文) and `order_by` (`relevance`, `cited_by`, `relevance_and_cited_by`), and each result carries `final_doc_id`, `cited_by_count` and `cited_by_levels`.
- `read_judgment` carries `case_history`: the case's upper and lower instances and its other documents.

### 2026-10-30 — law change events: `text_corrected`

#### Added

- Event type `text_corrected` (官方資料更正): an article's text changed while the official amendment date (`LawModifiedDate`) stayed the same — the official data was corrected, the act was not amended. `amended_on` is `null`; the changed articles are listed as for `amended`. The four first events of this kind (seq 1, 2, 3, 5), first reported as `amended`, now read `text_corrected`; their `seq`, `change_id` and other fields are unchanged.

### 2026-10-30 — `list_law_changes`, `get_law_change` live

#### Added

- `list_law_changes` and `get_law_change` are live (2026-10-30 21:21 UTC): change events of acts, from comparing daily snapshots of the official full text. The first 11 events are the acts whose official data changed between the snapshots of 2026-10-23 and 2026-10-30.
- The illustrative example in docs/tools.md is replaced by a real event (個人資料保護委員會籌備處辦事細則: two articles amended, one added).

### 2026-10-30 — review: `findings`

#### Added

- A review offers the artifact `findings`: the opinion's important issues (重要議題) as JSON items, in the page's order and wording, each with the contract clauses it names (the original clause text, and whether and how the revised contract changed it), the statutes it cites as {law, article} and the judgment numbers it cites. Reviews completed before 2026-10-30 have none.

### 2026-10-28 — Fast Legal: judgment searches by court, case type, year and cited article

#### Changed

- `fast_legal` research may limit a judgment search to the supreme courts (最高法院 / 最高行政法院), to one kind of case, to a range of decision dates or to judgments citing a given article, as `search_judgments` already allows. A judgment search is no longer held back until a provision has been read, so a question about a doctrine or a court practice with no provision of its own is researched from the judgments directly. The lookups are unchanged.

### 2026-10-28 — `search_rulings`: every ministry's rulings

#### Changed

- `search_rulings` searches the rulings of the Ministry of Labor, the Ministry of Economic Affairs (Company Act, Business Registration Act), the Ministry of Justice, the Financial Supervisory Commission, the Fair Trade Commission and the Personal Data Protection Commission Preparatory Office as well as the Ministry of Finance's; more ministries may be added.
- Each result gives `agency`, `date`, `status` (現行 / 停止適用 / 已廢止) with `status_date` and `status_note`, and `related_articles`, where the ruling's source gives them. A ruling no longer applied is returned with its status.
- `source` is on each result, the attribution of that ruling's own licence (CC BY 4.0 for the Personal Data Protection Commission Preparatory Office, 政府資料開放授權條款第1版 for the others); the response no longer carries one `source` for all results.
- A Ministry of Finance ruling's tax is `act` (was `tax`); its values are unchanged.

### 2026-10-27 — review: scanned PDFs

#### Added

- `review_contract` accepts a scanned PDF (or a PDF with scanned pages): the pages without a text layer are read from their images, in the contract's own script, and the review opinion opens with 「本合約由掃描檔辨識,金額、日期、名稱請對照原件。」. A scan that cannot be read is refused with `UPSTREAM_REJECTED` (`upstream_status: 400`), as a text-less PDF was before. Text PDFs and `.docx` / `.doc` are read as before. Live 2026-10-27 11:25 UTC.

### 2026-10-27 — drafting: every level drafts any document

#### Changed

- `draft_contract` at `high` and `large` now also drafts court and lawyer's documents (`doc_type`), neutral drafts and drafts under `mainland` / `other` law — every level drafts any contract or document. The `level_drafts_contracts_for_one_party` refusal is gone. Live 2026-10-27 09:15 UTC.

### 2026-10-26 — drafting: every level

#### Changed

- `draft_contract`: `high` and `large` draft any contract for one party (甲方 / 乙方) under Taiwan law; a court or lawyer's document, a neutral draft or another jurisdiction at those levels is refused with `INVALID_INPUT` (`detail: "level_drafts_contracts_for_one_party"`, was `model_not_open_for_contract_type`). `medium` is unchanged. `get_capabilities` no longer lists `draft.<level>.contract_types`. Live 2026-10-26 18:00 UTC.

### 2026-10-26 — `search_judgments` filters

#### Added

- `search_judgments` takes `case_category` (民事 / 刑事 / 行政 / 家事 / 懲戒 / 其他), `decided_from` / `decided_to` (ROC or AD year) and `cites_article` (judgments whose reasoning cites an article), applied in the search itself; each result carries `case_status` (and `takedown` when the judgment is on the takedown list). `court` 最高法院 / 最高行政法院 is now applied in the search itself; `court_filter` gains `filtered_in_search`. At most 10 judgments are searched per call. Live 2026-10-26 05:47 UTC.

### 2026-10-26 — `search_judgments`: case category, decision kind and year; court filter result

#### Added

- `search_judgments` results carry `case_category` (民事 / 刑事 / 行政), `decision_kind` (判決 / 裁定) and `decision_year` (ROC year), each `null` when it cannot be read; with `court`, the answer carries `court_filter` (`requested`, `matched`, `searched`, and a `note` when nothing matched). Existing fields unchanged. Live 2026-10-26 05:34 UTC.

### 2026-10-26 — `search_rulings`

#### Added

- `search_rulings` (the `lookup` permission; synchronous, no charge): the Ministry of Finance's tax rulings (財政部各稅法令函釋) and annual amount announcements — each result with `document_number` (發文字號), `summary`, `tax`, `article`, `passage`, `url`, `score` and `source` (the attribution the licence requires). A ruling is not law. Live 2026-10-26 05:16 UTC.

### 2026-10-26 — lookup calls retained for quality maintenance

#### Changed

- The arguments of the lookup tools (`get_article`, `get_laws`, `search_statutes`, `search_judgments`, `search_interpretations`, `read_judgment`) and `fast_legal`, and a summary of what each call returned (result count, each result's identifiers and score), are retained on the service side for quality maintenance. Tool arguments and responses are unchanged. From 2026-10-26 05:12 UTC.

### 2026-10-25 — one more review type (設備維護保養)

#### Added

- `review_contract` `review_type` 設備維護保養 (設備使用方 / 維護廠商), at every level (`medium`, `high`, `large`); `get_capabilities` `review.review_types` lists all twenty-two. Live 2026-10-25 14:27 UTC.

### 2026-10-25 — review_type guidance

#### Changed

- `review_contract` description: when the contract is one of the listed types (judged by its content, not only its title), send `review_type` with one of that type's two parties as `represented_party`; otherwise do not send it. Live 2026-10-25 13:37 UTC.

### 2026-10-25 — review: one rule on every level

#### Changed

- `review_contract`: every level (`medium`, `high`, `large`) reviews any contract with the same parameters. `represented_party` (the party as the contract names it, or 甲方 / 乙方) and `client_instructions` are required on every level; with `review_type`, `represented_party` must be one of the type's two parties — it no longer defaults to the first. A `review_type` outside `get_capabilities` `review.review_types` is ignored at every level. `get_capabilities` `review` no longer lists `represented_party` values. Live 2026-10-25 13:27 UTC.

#### Removed

- `review_contract` arguments `contract_type_hint` and `requested_jurisdiction`, and the response fields `jurisdiction`, `represented_party_sent` and `contract_type_hint`. The review deliverables no longer carry internal reference markers.

### 2026-10-25 — review opinion: one issue list

#### Changed

- The review opinion (`review_comments`, `memo`) is one numbered list of issues under 「重要議題」. An issue not reflected in the revised contract ends with 「(此項未納入修訂稿,請評估是否修改。)」. Live 2026-10-25 13:19 UTC.

### 2026-10-25 — review: a represented party is required

#### Changed

- `review_contract` no longer accepts a neutral `represented_party` (`neutral`, `中立`, `雙方`, `both parties` …) at any level (`medium`, `high`, `large`): a review is always for one party of the contract. Such a call is refused with `INVALID_INPUT` (`context.field: "represented_party"`, `detail: "represented_party_neutral"`, `choices` 甲方 / 乙方) before anything is sent; no job is created. `get_capabilities` `review.represented_party` is now `["party_a", "party_b"]`. `draft_contract` is unchanged (neutral still drafts for both sides in balance). Live 2026-10-25 11:31 UTC.

#### Removed

- The neutral review at `high` and `large` (added earlier today).

### 2026-10-25 — one more review type (銷售代理・居間)

#### Added

- `review_contract` `review_type` 銷售代理・居間 (委託方 / 代理商), at every level (`medium`, `high`, `large`); `get_capabilities` `review.review_types` lists all twenty-one. Live 2026-10-25 11:04 UTC.

### 2026-10-25 — four more review types

#### Added

- `review_contract` `review_type` 不動產委託銷售 (委託人 / 不動產經紀業者), 資訊系統維運與代管服務 (服務使用方 / 服務提供方), 室內裝修工程承攬 (定作人 / 承攬人) and 交通事故損害賠償和解 (受害人 / 加害人), at every level (`medium`, `high`, `large`); `get_capabilities` `review.review_types` lists all twenty. Live 2026-10-25 10:31 UTC.

### 2026-10-25 — neutral at high and large

#### Added

- `review_contract` at `high` and `large`: `represented_party` may be neutral (`neutral`, `中立`, `both parties` …) — the contract is reviewed from both parties' neutral standpoint. Live 2026-10-25 06:28 UTC.

### 2026-10-25 — high and large review any contract

#### Changed

- `review_contract` at `high` and `large` reviews any contract type: send `represented_party` (the party as the contract names it, or 甲方 / 乙方) and `client_instructions`; `review_type` remains available for the types in `get_capabilities` `review.review_types`. Live 2026-10-25 06:07 UTC.

### 2026-10-24 — review types: either party

#### Changed

- **`get_capabilities` `review.review_types`**: each entry is now `{"type", "represented_parties": ["<party>", "<party>"]}` — the type's two parties. It replaces the single `represented_party`. Live 2026-10-24 03:13 UTC.
- **`review_contract` with `review_type`**: `represented_party` may be either party of the type (omitted: the first). Another party is refused with `INVALID_INPUT` (`detail: "not_a_party_of_review_type"`, `accepted`) where it was `fixed_by_review_type` (`expected`).

### 2026-10-24 — three more review types (勞動契約, 冷鏈運送, 保密協議)

#### Added

- `review_contract` `review_type` 勞動契約 (for 受僱人), 冷鏈運送 (for 託運人) and 保密協議 (a one-way non-disclosure agreement, for 接收方), at every level (`medium`, `high`, `large`); `get_capabilities` `review.review_types` lists all sixteen. Live 2026-10-24 03:02 UTC.

### 2026-10-23 — statute status: effective dates after promulgation

#### Fixed

- Status (`status`, `effective_note`) of articles promulgated with 「自公布日施行」: in force from the third day counting the day of promulgation (中央法規標準法第 13 條), not on the day itself. Live 2026-10-23 17:04 UTC.
- 「自公布後 N 年施行」 is now read like 「…個月後施行」 (the same day N years later): 資源循環推動法 第 14 條、第 38 條 (promulgated 2026-06-17, two years) now show `not-yet-effective` until 2028-06-17. Live 2026-10-23 17:04 UTC.

#### Documented

- Change events (not live yet) gain `effective_basis` (`official_date` / `statutory_rule` / `null`) and `effective_note`; the illustrative example is updated.

### 2026-10-23 — change events documented ahead (not live yet)

#### Documented

- [`list_law_changes` and `get_law_change`](docs/tools.md#change-events-list_law_changes-get_law_change-not-live-yet): event fields, types and behaviour, with an **illustrative** example (not a real event). The tools go live once an act changes in the official data after 2026-10-23; that date, and the switch to a real example, will be recorded here.

### 2026-10-23 — statutes: pcode on results, get_laws; full-text snapshots begin

#### Added

- `get_article` and `search_statutes`: each article result has `pcode`, the act's 法規代號 (`null` when the act is not on the national law database). Live 2026-10-23 16:52 UTC.
- New tool [`get_laws`](docs/tools.md#get_laws): 1–50 pcodes or act names (full, short or former names) → each act's pcode, current name, level, status, `amended_on` and `url`, or `found: false`. Live 2026-10-23 16:52 UTC. `tools/list` now has fourteen tools.
- Full-text snapshots of every act, taken by the daily rebuild from the 法務部 OpenAPI whenever an act changes; the first (all 11,803 acts) on 2026-10-23 16:52 UTC. Change events and the tools to read them follow when two snapshots of a changed act exist.

### 2026-10-23 — statute results: article_url

#### Added

- `get_article` and `search_statutes`: each article result has `article_url`, the article's own page on the national law database (`LawSingle.aspx?pcode=…&flno=…`), for acts and administrative orders; `null` when there is no single-article page (a whole-act result, an act not on the database, an article number that cannot be read as one article). `url` is unchanged: the whole act's page.

### 2026-10-23 — draft_summary: a reason for every suggested term; fixed headings

#### Fixed

- `draft_summary`, **建議的商業條件**: each point now gives its reason for the suggestion; it no longer carries a placeholder 「—— 理由。」 with no reason.
- `draft_summary`: the four section headings are always written the same way — `**起草重點**`, `**建議的商業條件**`, `**仍需您決定的事項**`, `**主要風險與注意事項**` — where some summaries had them without bold. The format is now described under [`draft_summary` format](docs/tools.md#draft_summary-format); a future change to it will be recorded here before it is deployed. Summaries of drafts made before are unchanged.

### 2026-10-23 — job outputs kept per customer; job_id is opaque

#### Changed

- A new review, draft, revision or comparison job's outputs are stored separately for each customer. Jobs submitted before keep their outputs and identifiers; `get_job`, `get_artifact` and downloads work for both.
- `job_id` is documented as an opaque string: store it and send it back as received, without parsing it or assuming its length or characters (it may contain `~`).

### 2026-10-23 — keys: permitted tools and prepaid balance

#### Added

- Per-key permitted tools: `tools/list` lists only the tools a key may use; any other tool returns `TOOL_NOT_PERMITTED` (`context.tool`). A change applies from the next request.
- Prepaid balance: a prepaid key whose balance is zero or below gets `QUOTA_EXCEEDED` (`context.balance_micros`) for a charged job (`high` / `large`); `medium`, the lookups and `get_job` / `get_artifact` keep working, and running jobs finish (see [Keys](docs/tools.md#keys-permitted-tools-and-prepaid-balance)).
- A disabled key is refused with HTTP 401, as an unknown one.

### 2026-10-23 — statute search: a new query waits for its rewrite; results fill top_k

#### Changed

- `search_statutes`: a new legal-concept or plain-language query waits for its rewrite to finish, up to 4.5 s, so one call gets the full result (most take 1–4 s); a query asked before still answers almost at once. `timed_out` now only when the rewrite takes longer than that; calling again a little later gives the full result.
- `search_statutes` fills `top_k` whatever `rewrite` says; with `level`, the rewrite's searches are also asked at that level. Fewer only when the source has no more. 我媽過世後發現她欠了卡債 with `level` `law` and `top_k` 10 now returns 10 articles on the first call.
- Measured over 55 test queries none asked before, `top_k` 20: article numbers p50 0.4 s; other queries p50 2.2 s, the slowest 4.5 s (5.0 s with `level`).

### 2026-10-23 — statute search: same query, same results; `rewrite` in the result

#### Added

- `search_statutes` result: `rewrite` — `applied`, `timed_out`, `not_applicable` or `failed` (see [`search_statutes`](docs/tools.md#search_statutes)).

#### Changed

- `search_statutes`: a query's rewrite and searches are kept until the daily rebuild changes the statute tables (or the service restarts), so the same query returns the same results all day. A rewrite that did not finish in time is completed in the background and used by the next call of the same query.

### 2026-10-23 — statute search: level ranks as without it; repealed after current

#### Changed

- `search_statutes` with `level`: ranked the same way as without `level`, then only that level kept; the same search at that level fills `top_k` if needed. 老闆不給加班費 with `level` `law` now has 勞動基準法第24條 first.
- `search_statutes`: unless the query names an act, repealed articles come after current ones.

### 2026-10-23 — statute search: level is rewritten too; results fill top_k

#### Changed

- `search_statutes` with `level`: a legal concept or plain-language query is rewritten as without `level`, and the results are only of that level (`law` = acts, `order` = administrative orders).
- `search_statutes` fills `top_k`: a plain-language query no longer returns only 1–2 articles; after the articles that match well come those that match less well, most relevant first. Fewer than `top_k` only when the source has no more.

### 2026-10-23 — statute search: legal concepts and plain language

#### Changed

- `search_statutes`: a query that is not an article number or an act's name (不當得利, 老闆不給加班費) is rewritten into the articles that decide it before searching; those articles, the headings of the acts and the query's own words are ranked together. Each suggested article is read from the source. Without an answer from the rewrite within about 2 s, the query is searched as before. Measured over 55 test queries: article numbers p50 0.40 s, other queries p50 1.9 s.
- The five synchronous lookups no longer all "call no model": `search_statutes` does for the rewrite above; the other four do not.

### 2026-10-23 — statute search: article numbers, short and former names, 且 / 或 / 排除, status; 釋字第804–813號 not provided

#### Added

- `search_statutes` reads an act and an article number (民法184, 民法第一百八十四條, 民法一八四, 刑法185-3, 民法第184條之1, 勞基法 84-1, 勞動基準法第9條第1項): the first result is that article, as `get_article` returns it. An article that does not exist is searched as words (no error). An act's name alone searches that act.
- `search_statutes` syntax: space or `&` / `＆` = and; `+` / `＋` = or; a leading `-` / `－` excludes results whose text or act name contains the word, applied before the list is cut to `top_k`.
- Statute results (`get_article`, `search_statutes`): `status` is `in-force`, `repealed`, `not-yet-effective` or `unknown`; `amended_on` is the act's last amendment date; `effective_note` when the act or the article's promulgated wording is not yet in force (民法第1223條). From 法務部全國法規資料庫 OpenAPI, rebuilt daily.
- Short and former names of acts (立法院開放資料 ID301, plus common short names such as 民訴, 刑訴, 行訴, 強執法, 國賠法, 家事法, 租賃條例): accepted by `get_article`, `search_statutes` and its `law`. 電腦處理個人資料保護法 → 個人資料保護法.

#### Changed

- Repealed acts are marked `repealed` (出版法, 動員戡亂時期臨時條款, 基本工資審議辦法 were `in-force`), and `search_statutes` returns them with that status rather than leaving them out.
- `search_statutes` `law` searches within that act instead of filtering a general search.
- `search_interpretations` covers 釋字第1號至第803號. 釋字第804號至第813號 are not provided (they are not on the official 司法院資料開放平臺): not returned, `read_judgment` `NOT_FOUND`, change records from them not shown (釋字第528號 `standing` `unknown`). The `source` text states the official sources.

### 2026-10-22 — draft notes: wrong citations corrected; `get_job` `note_check`

#### Added

- `get_job` `note_check` on a finished draft: `{checked, corrected, removed}` for the statute citations in `draft_summary`. `null` for other capabilities and for earlier drafts.

#### Changed

- `draft_summary`: a citation to the wrong article is now corrected to the article that says what the sentence says, rather than having its number removed. When a number is removed, the sentence is reworded so it does not point at a missing article (no leftover 「該條」 or 「同條」). Tables and quoted blocks keep their layout.

### 2026-10-22 — draft notes: statute citations checked; no summary line for a finished draft

#### Changed

- `draft_summary`: every statute article it cites (「<法規名>第 N 條」) is checked against the current article text before the file is written. A wrong number is corrected or removed, and a statutory term that contradicts the article is corrected. If a citation cannot be checked, its article number is removed and the law name is kept. The drafted contract itself is unchanged.
- `get_job` `summary.line` is `null` for a finished draft (it used to be a fixed sentence with no information).

### 2026-10-22 — three more review types (最高限額抵押, 會計師委任, 不動產附負擔贈與)

#### Added

- `review_contract` `review_type` 最高限額抵押 (for 抵押人), 會計師委任 (for 委任人) and 不動產附負擔贈與 (for 贈與人), at every level (`medium`, `high`, `large`); `get_capabilities` `review.review_types` lists all thirteen. `get_capabilities` example re-captured.

### 2026-10-22 — four more review types

#### Added

- `review_contract` `review_type` 合夥 (for 非執行業務合夥人), 收購意向書 (for 出售股東), 保證 (for 保證人) and 金錢借貸 (for 貸與人), at every level (`medium`, `high`, `large`); `get_capabilities` `review.review_types` lists all ten. `get_capabilities` example re-captured.

### 2026-10-21 — step-by-step progress for every job

#### Added

- `get_job` `after_seq` for `review`, `draft`, `revise` and `compare` (as `fast_legal`): `events` after that number and `last_seq`; each event `{seq, ts, type, step, text, detail?}` — step code, Chinese text, and what the job is on (a count, or the clause number and heading being worked on), ending with `done`.
- `progress.text`: the current step in Chinese, on every `get_job` reply.
- docs/job-lifecycle.md: the complete stage list of each capability (code, Chinese name, fraction), per path.

### 2026-10-21 — three more review types

#### Added

- `review_contract` `review_type` 經銷 (for 經銷商), 買賣 (for 買受人) and 軟體開發委託 (for 委託方), at every level (`medium`, `high`, `large`); `get_capabilities` `review.review_types` lists all six. `get_capabilities` example re-captured.

### 2026-10-21 — review at `high` and `large` for three contract types

#### Added

- `review_contract` `review_type` (住宅租賃 / 國外團體旅遊 / 搬家服務, listed in `get_capabilities` `review.review_types` with each type's represented party) and `client_instructions`: the type-specific review, at any level.
- `review_contract` `model` `high` and `large` are open, for those `review_type`s only; charged by usage like a `high` / `large` draft. Without `review_type` they are refused with `INVALID_INPUT` (`detail: model_not_open_for_review_type`, `open_review_types`). `medium` is unchanged.

### 2026-10-21 — interpretation change status kept up to date; source wording

#### Changed

- The change status of 釋字 and 憲判字 is checked daily against new 憲判字: a judgment with no sentence that could change or supplement an interpretation is added automatically; one with such a sentence is read by a person before the status moves past it. `standing_checked_through` always names the last judgment checked.
- `source` now reads 「出處：司法院釋字第1號至第813號解釋取自憲法法庭網站（cons.judicial.gov.tw）；憲法法庭判決取自司法院資料開放平臺（依該平臺授權條款註明出處）。變更狀態依上開全文整理，查核至…」.

### 2026-10-21 — `search_interpretations`; the change status of 釋字 and 憲判字

#### Added

- `search_interpretations` (synchronous, free): 司法院釋字第1號至第813號 and 憲法法庭憲判字, each result with its section (解釋爭點 / 解釋文 / 理由書; a 憲判字's own heading), a `doc_id` for `read_judgment`, and its change status.
- Change status (`standing`: changed / supplemented / none / unknown, with `changed_by`, `supplemented_by`, `changes`, each carrying the later decision's own sentence as `evidence`) on `search_interpretations` results and on a 釋字 or 憲判字 read with `read_judgment`. Checked through 憲法法庭憲法法庭115年憲判字第7號判決 (2026-10-08); `source` names where the texts come from.

### 2026-10-20 — 經銷, 動產買賣 and 軟體開發委託 open at every level

#### Changed

- 經銷 (`distribution`), 動產買賣(採購 / 供貨) (`purchase`) and 軟體開發委託 (`sw_dev`) are on the one contract-type list (`draft.<level>.contract_types`): `high` and `large` now draft them with their minimum-content guidance instead of refusing them; `medium` is unchanged. Medical software development stays 醫療軟體開發委託.

#### Removed

- `draft.default_floor_types` and `draft.default_floor_models` in `get_capabilities` — those types are now listed under `draft.<level>.contract_types`. `get_capabilities` example re-captured.

### 2026-10-20 — 銷售代理・居間(招攬客戶) added to the Draft contract-type list

#### Added

- 銷售代理・居間(招攬客戶) (`agency`): the agent solicits customers for the principal, the principal contracts with each customer directly, and the agent is paid a commission without buying, reselling or holding stock — a sales agency (代辦商) or a brokerage (居間), representing the principal. A distributorship (經銷), a bare 代理 / 代理商, real property, shares, licences, consignment sales (代銷), leases, franchises, and marriage, insurance, securities, investment or labour brokerage are not this type. `get_capabilities` example re-captured.

### 2026-10-20 — 醫療軟體開發委託 added; 合資 limited to companies limited by shares

#### Added

- 醫療軟體開發委託 (`sw_dev_medical`, custom software development in a medical setting — a hospital, clinic, outpatient registration, medical records, a medical device, a pharmacy, long-term care, dentistry or health checks — representing the commissioning party) joins the contract types every open Draft level drafts with minimum-content guidance. A software-development contract in such a setting is drafted with this type's guidance at every level, the default included; one without it is unchanged.

#### Changed

- 合資 (`joint_venture`) applies to a joint venture forming a company limited by shares (股份有限公司); one forming a 有限公司 is no longer drafted with this type's guidance.

### 2026-10-20 — 不動產委託銷售 and 合資 added to the Draft contract-type list

#### Added

- 不動產委託銷售 (`brokerage_re`, an owner's brokerage listing of real property, representing the owner) and 合資(共同設立股份有限公司) (`joint_venture`, a joint venture forming a company limited by shares, representing one venturer) join the contract types every open Draft level drafts with minimum-content guidance. `get_capabilities` lists them in `draft.<level>.contract_types`; the example in docs/tools.md is re-captured.

### 2026-10-20 — model is a level; four lookup tools

#### Changed

- `model` (draft_contract, review_contract, compare_contracts, revise_contract) is a level: `medium` (the default; local, free), `high` or `large`. The earlier model names are no longer accepted (`INVALID_INPUT`, `context.accepted` lists the levels). `get_capabilities` reports levels: `models` lists `medium` / `high` / `large` without model ids; `capabilities.<capability>.default_model` is `medium`; `models` / `implemented_models` and the per-level sections (`draft.medium`, `draft.high`, `draft.large`, `review.<level>`) use level names; `draft.default_floor_models` is `["medium"]`. A submission's `model` echo is the level. This changelog's earlier entries are rewritten in level names.

#### Added

- `get_article`, `search_statutes`, `search_judgments`, `read_judgment`: synchronous statute and judgment lookups — no job, no charge, the same sources Fast Legal reads. Errors: `NOT_FOUND`, `INVALID_ARGUMENT`, `RETRIEVAL_FAILED` (see docs/tools.md).

### 2026-10-20 — fast_legal names no model

#### Changed

- The `fast_legal` description, its `level` documentation and the earlier changelog entries describe the levels without naming any model: `medium` is free and the fastest; `high` is charged by usage; `large` is charged by usage and researches the most deeply. The live description in docs/tools.md is updated verbatim.

### 2026-10-20 — 不動產附負擔贈與 and 設備維護保養 added to the Draft contract-type list

#### Added

- 不動產附負擔贈與 (`gift`, a gift of real property subject to a burden, representing the donor) and 設備維護保養 (`equip_maint`, annual maintenance of physical equipment at the user's site, representing the equipment user) join the contract types every open Draft model drafts with minimum-content guidance. `get_capabilities` lists them in `draft.<model>.contract_types` for `medium`, `large` and `high`; the examples in docs/tools.md show the nine-type list.

### 2026-10-20 — fast_legal levels medium / high / large

#### Changed

- `fast_legal(question, level)`: `level` is `"medium"` (default; free, the fastest), `"high"` or `"large"` (the deepest research). `high` and `large` are charged by usage. Any other value → `INVALID_INPUT` with `context: {"field": "level"}`.
- `get_job` for a `fast_legal` job at `high` or `large`: `cost_status` is `not_final` while processing and `settled` once the job is `completed` or `failed`, with `cost: {amount_micros, currency: "USD", final: true}` (a failed job is settled at 0). `answer_markdown` remains the answer alone; read the charge from `cost`.
- The live `fast_legal` description and input schema (`level` enum) in docs/tools.md are updated verbatim.

### 2026-10-20 — legal_research retired; fast_legal levels

#### Removed

- `legal_research` (Legal Research, the deeper research capability) is retired. It is no longer listed by `tools/list` (which now returns eight tools), and a call returns "Unknown tool". `get_job` / `get_artifact` no longer serve `legal_research` jobs, and its `research` artifact is gone. Its sections, examples and the advice to follow `fast_legal` with `legal_research` are removed from the README, quickstart, tools, artifacts, job lifecycle, errors and curl examples.
- `evidence.deep_research_recommended` is removed from `fast_legal` results. `evidence` now has exactly `status` (`COMPLETE` | `INSUFFICIENT_EVIDENCE`), `insufficiency_reason` and `review_outcome`.

#### Added

- `fast_legal(question, level)`: optional `level`, `"medium"` (default; AurCounsel's local model, no charge) or `"high"` (charged by usage). Any other value → `INVALID_INPUT` with `context: {"field": "level"}`.
- `get_job` for a `fast_legal` job returns `level` and `cost` / `cost_status`: for `high`, `cost_status` is `not_final` while processing and `settled` once the job is `completed` or `failed`, with `cost: {amount_micros, currency: "USD", final: true}` (a failed job is settled at 0); for `medium`, `cost` is `null` and `cost_status` is `unsupported`. `answer_markdown` is the answer alone and carries no cost line.
- A failed `fast_legal` job is documented with its `failure.error_code` (`RETRIEVAL_FAILED` / `FAST_UNAVAILABLE`), as the live description states; the earlier "no `failure` block" statement is removed.
- `fast_legal` description and input schema, `get_job` description (settled capabilities now include `fast_legal` at level `high`) and the cost support matrix updated.

### 2026-10-20 — Fast Legal: no evidence-status line in the answer; interim marker withdrawn

#### Changed

- A Fast Legal answer no longer ends with an evidence-status line; `evidence` is unchanged as a structured field.
- `evidence.status` is the answer review's own result. The interim rule (every answer `INSUFFICIENT_EVIDENCE` with the fixed "unverified" reason) is withdrawn.
- Citations the answer made without having retrieved them are looked up before delivery and kept, corrected or removed.

### 2026-10-20 — Fast Legal: constitutional interpretations

#### Added

- Fast Legal searches the constitutional interpretations (釋字 1–813) alongside its judgment searches; a cited 釋字第N號 appears in `sources` with `kind: "interpretation"`, its number, date and link, or as `not_retrieved` when nothing retrieved it.
- `sources_summary.retrieved_not_cited.interpretations`.

### 2026-10-19 — Fast Legal sources: statute quotes and 項 / 款 checked

#### Changed

- `sources[].quote_not_found` now also checks a passage the answer gives as a retrieved statute's words, sentence by sentence; it is `null` when nothing was retrieved to check against.
- A quotation beside an unretrieved statute is no longer rewritten as （未查證，轉述：…）.

#### Added

- `sources[].cited_item_not_found` (statutes): a cited 第N項 / 第N款 the retrieved article does not have.

### 2026-10-19 — 交通事故損害賠償和解 added to the Draft contract-type list

#### Added

- 交通事故損害賠償和解 (settlement of traffic-accident damages) joins the contract types every open Draft model drafts with minimum-content guidance (`get_capabilities` `draft.<model>.contract_types`).

### 2026-10-19 — three contract types added to the Draft contract-type list

#### Added

- 冷藏食品配送運送 (refrigerated food delivery carriage), 會計師委任 (engagement of a CPA) and 資訊系統維運與代管服務 (IT operations and hosting services) join the contract types every open Draft model drafts with minimum-content guidance (`get_capabilities` `draft.<model>.contract_types`).

### 2026-10-18 — 金錢借貸 added to the Draft contract-type list

#### Added

- 金錢借貸 (money loan) joins the contract types every open Draft model drafts with minimum-content guidance (`get_capabilities` `draft.<model>.contract_types`).

### 2026-10-18 — one contract-type list for every Draft model

#### Changed

- The contract types with minimum-content guidance are one list shared by every open Draft model (`get_capabilities` `draft.<model>.contract_types` is identical for each); the default model also drafts them with that guidance.
- A further local drafting option was built but not open for `draft_contract` (`PERMISSION_DENIED`); it is no longer offered.

### 2026-10-18 — `draft_contract` on `high` open

#### Added

- `draft_contract` with `model: "high"` is open for the contract types `get_capabilities` lists under `draft.high.contract_types` (now 室內裝修工程承攬 and 僱傭); other types are refused with `INVALID_INPUT`, never switched to another model. `high` drafts are settled in `get_job` `cost`.

### 2026-10-18 — `high` model, per-level status

#### Added

- `model: "high"` is built for `draft_contract` and `review_contract` and not open (`PERMISSION_DENIED`).
- `get_capabilities`: `capabilities.<capability>.models` = levels open now, `implemented_models` = levels built; per level `{"enabled": true|false}`; `draft.large` / `draft.high` also carry `contract_types` (open now), `jurisdiction`, `represented_party`.

#### Changed

- `review_contract` with `model` `large` or `high` returns `PERMISSION_DENIED` (was `INVALID_INPUT` for `large`).
- `draft_contract` with a model that does not draft the contract type returns `INVALID_INPUT` (`detail: model_not_open_for_contract_type`), was `UPSTREAM_REJECTED` 400.

### 2026-10-18 — cost wording

#### Changed

- `cost` is documented as the amount the job is settled at; the documentation no longer describes how it is computed. Verbatim `get_job` description re-captured.

### 2026-10-18 — `get_capabilities`, `review_contract` `model`, compare / revise closed

#### Added

- `review_contract` accepts `model`, limited to the models `get_capabilities` offers — now only the default; the `large` review is implemented but not open (`model: "large"` → `INVALID_INPUT`).
- `draft_contract` with `model: "large"` also accepts 僱傭 (employment) contracts.
- `get_capabilities` (read-only): open capabilities, accepted levels, contract types per level — read from the service's capability table.
- Error code `PERMISSION_DENIED` — capability not open; nothing sent, no job.
- `revise_contract` is registered again but not open.

#### Changed

- `compare_contracts` is closed: every call returns `PERMISSION_DENIED`.
- A job interrupted by a service restart is settled at 0 (`cost_status: settled`).
- `draft_contract` `represented_party` description no longer says it can be omitted for a neutral draft. Verbatim descriptions and schemas re-captured.

### 2026-10-18 — job cost

#### Added

- `get_job` returns `cost_status` (`settled` / `not_final` / `unsupported`) and, when settled, `cost: {amount_micros, currency: "USD", final: true}`. The amount is the amount the job is settled at, fixed when the job ends. Failed jobs are settled at 0. Supported now: `draft_contract` with `model: "large"`; all other capabilities / models report `unsupported`. Verbatim `get_job` description re-captured.

### 2026-10-18 — `draft_contract`: `large`, required jurisdiction

#### Added

- `draft_contract` accepts `model: "large"`. It is available only for 室內裝修工程承攬 (interior fit-out works) contracts under Taiwan law with a represented side; any other type is refused before a job exists (`UPSTREAM_REJECTED`, `upstream_status` 400) and is never switched to another model. Omitting `model` behaves as before (`medium`).
- Error code `MISSING_FIELD` (`context.field` names the field). `draft_contract` without `requested_jurisdiction` returns it, with nothing sent.

#### Changed

- `requested_jurisdiction` is documented as required for every draft (it was described as a deployment property); `represented_party` stays required for a contract draft. Verbatim `draft_contract` description and schema re-captured.

### 2026-10-17 — presenting evidence and sources

#### Changed

- Clients are no longer asked to display `evidence.status` and its reason next to the answer. The answer is the main content; `evidence` is supporting status information. The fixed interim `INSUFFICIENT_EVIDENCE` marker is a transitional label, not an assessment of the individual answer, and may be left out of the main answer area. Genuine insufficiency, failures and other concrete limitations must still not be presented as verified. Legal sources are presented from `sources`. New section: [Presenting evidence and sources](docs/tools.md#presenting-evidence-and-sources). No API change.

### 2026-10-17 — `fast_legal` sources

#### Added

- A completed `fast_legal` job's `get_job` reply carries `sources`: the statutes and judgments the final answer cites. Each entry has `cited_as`, `retrieval` (statute: `text` / `excerpt` / `listed` / `not_retrieved`; judgment: `read` with `full_text.complete` / `excerpt` / `listed` / `cited_in_retrieved_judgment` / `not_retrieved`) and the retrieved identity, text, link and date; `text_truncated` marks a cut statute text. The reply also carries `sources_summary`, which counts them and the retrieved results not cited. Jobs from before this change have `null`. Verbatim `get_job` description re-captured.

### 2026-10-17 — `fast_legal` progress and incremental answer

#### Added

- `get_job` takes an optional `after_seq`. On a `fast_legal` job the reply adds `events` (progress steps, the answer text while it is written, and a final `done`) after that sequence number, plus `last_seq`. Repeated polls repeat nothing. Events are kept for one hour after the job ends; the sweep runs about every 15 minutes. Verbatim description and schema re-captured.
- `fast_legal` `get_job` replies carry `draft_check` (`A` / `B` / `C`) on a completed job: how the answer differs from the draft streamed while it was written.

#### Changed

- `fast_legal` `progress` while `processing` is the job's current step (`{"step", "text"}`) instead of one fixed value.
- Corrected the interim evidence description: a genuinely insufficient answer keeps its own `insufficiency_reason` and has `deep_research_recommended: true`. Only answers carrying the fixed interim marker have the "unverified" reason and `false`. `evidence.status` is not, on its own, a legal verification result.

#### Unchanged

- A client that does not send `after_seq` gets the same reply as before, apart from the two additive fields above. There is still no cancel operation and no sources list.

### 2026-10-17 — documentation brought in line with the live server

#### Removed

- `revise_contract` has been withdrawn from the server and is no longer in `tools/list` (calling it returns `Unknown tool`). `tools/list` returns seven tools. Revision jobs submitted before the withdrawal can still be read with `get_job` / `get_artifact`; the docs keep that read-side guidance and drop the submission guidance.

#### Changed

- `draft_contract`: `represented_party` is required for a contract (no `doc_type`); a contract draft without it is refused with `INVALID_INPUT`. The live description still ends with "Omit to draft neutrally" — that sentence is out of date; send `neutral` instead. New optional argument `model`. Verbatim description and schema re-captured.
- `compare_contracts`: documents may also be sent by reference, `file_a_ref` + `file_b_ref`, instead of `file_a_b64` + `file_b_b64` (both sides the same way). Only `file_a_name` and `file_b_name` are schema-required. Verbatim description and schema re-captured.
- `get_job` / `get_artifact`: verbatim descriptions re-captured (they now describe `revise` jobs and their artifacts). The `context.accepted` artifact vocabulary has thirteen names (adds `redline_docx`).
- `fast_legal`: documented the interim rule — every delivered answer is currently `INSUFFICIENT_EVIDENCE` with an "unverified" `insufficiency_reason` and `deep_research_recommended: false`; the notice is not inside `answer_markdown`, so clients must render `evidence`. Clients should decide on `legal_research` from `evidence.status`, not from `deep_research_recommended`.
- Failed `fast_legal` / `legal_research` jobs carry no `failure` block and no reason.

#### Added

- `/upload`: how to obtain a `file_ref` (raw bytes in, `file_ref` out; one hour; owner-only; revocable; 50 MB; HTTP statuses).
- Rate limiting: 120 requests per client IP per 60 seconds; `429 Too Many Requests` with `Retry-After: 60`.
- Entitlements: a submission the token is not entitled to returns `UPSTREAM_REJECTED` with `context.upstream_status: 403`.
- Error codes: `EMPTY_FILE`, `FILE_TOO_LARGE`, `UNSUPPORTED_FILE_TYPE`, `INVALID_FILE_PAYLOAD`, `FILE_REF_NOT_USABLE`, `ARTIFACT_TOO_LARGE` (text artifacts over 8 MB are served by URL only), `UPSTREAM_REJECTED`, `UPSTREAM_ERROR`, `UPSTREAM_UNREACHABLE`.
- Retry guidance: submissions are not idempotent (re-sending creates a second job); there is no cancel operation.

### Added

- `fast_legal` tool (Fast Legal): bounded legal research with an evidence-sufficiency status (`COMPLETE` / `INSUFFICIENT_EVIDENCE`, model-assessed). Poll `get_job` for `answer_markdown` and `evidence`, or read `get_artifact(job_id, "fast_answer")`. Independent of `legal_research`: it never calls it, and the caller decides whether to follow up with `legal_research`. Documented in README, quickstart, tools, job lifecycle and curl examples.
- `legal_research` tool (Legal Research): submit a legal question, poll `get_job`, read `research_markdown` or `get_artifact(job_id, "research")`. Documented in README, quickstart, tools, job lifecycle and curl examples.

### Changed

- `review_contract`: `represented_party` is required. A call without it is refused with `INVALID_INPUT` and a readable message before anything is sent; there is no automatic party detection. Docs and schema capture updated to the live server.
- Authentication is required: every MCP request, including artifact downloads, must carry `Authorization: Bearer <AURCOUNSEL_MCP_TOKEN>`. Missing or invalid token: `401 Unauthorized`.
- Jobs and artifacts are scoped to the authenticated identity; reading another identity's job or artifact returns `403 Forbidden`. A job or artifact identifier alone does not grant access.
- README, quickstart, curl, Python and client-configuration examples updated to send the bearer header from `$AURCOUNSEL_MCP_TOKEN`; errors and artifacts pages document `401` / `403`.

### Added

- Initial public repository information architecture.
- Public AurCounsel MCP endpoint documentation.
- Documentation for the primary tools:
  - `review_contract`
  - `draft_contract`
  - `compare_contracts`
  - `get_job`
  - `get_artifact`
- Public asynchronous job lifecycle with:
  - `submitted`
  - `processing`
  - `completed`
  - `failed`
  - `unknown`
- Explicit terminal-failure semantics: partial/generated internal artifacts are not completed deliverables.
- Quickstart, architecture, artifact, error, security, and example documentation.
- Machine-truth verification markers for live schemas, response shapes, artifact vocabulary, authentication, and executable examples.
- MIT license for the contents of this repository.
- Security policy naming GitHub private vulnerability reporting as the channel for vulnerability reports.

### Verified against the live endpoint

- Exact descriptions and JSON input schemas for all five tools, from a live `tools/list`.
- Transport contract: JSON-RPC 2.0 over POST, protocol version `2025-06-18`, dual `Accept` requirement, SSE response framing, no session header, and the edge network's rejection of some user agents.
- `get_job` response shape, canonical status field, and the `completed`, `processing`, and `failed` bodies.
- One authorised `review_contract` submission of a synthetic contract, followed from submission to `completed`: the success-response shape, the `job_id` field path, ten `get_job` reads, and the observed `progress` stages.
- The twelve-value artifact vocabulary, taken verbatim from the server's own `context.accepted`.
- `get_artifact` response shape for available text artifacts, binary artifacts, and a terminally failed job. The bodies published in [artifacts.md](docs/artifacts.md) are sanitized examples in that verified shape — identifiers, URLs, and document content are placeholders — not verbatim captures.
- Error envelopes at all three layers: transport, tool execution, and application.
- Authentication state: none enforced at the MCP endpoint at the time of that capture (superseded: a bearer token is now required — see Changed above).
- `serverInfo.name` is `legalos` on the live deployment. That is the server identifier returned on the wire — a compatibility identifier for clients that key off `serverInfo.name` — and it is reproduced here unchanged. The product documented by this repository is AurCounsel; server-emitted strings are never rewritten, and this repository's own prose says AurCounsel throughout.
- `examples/curl.md` and `examples/python_client.py`, both executed as written.

### Pending verification before publication

- **PENDING_AUTH** — `draft_contract` and `compare_contracts` write to production and were never called: their success-response shapes, the six draft/compare artifact media types, and the `PARTY_CONFIRMATION_REQUIRED` refusal. The `review_contract` submission that was authorised does not establish these by analogy.
- **UNRESOLVED** — a `get_job` reading of `submitted` (the status appeared only in the submission response), `unknown` status behavior, failure detail beyond `JOB_FAILED`, the full progress-stage vocabulary, the transition set, rate limits and retry hints, artifact-URL access control, and the two client configuration file formats.
- The `get_artifact` response bodies in [artifacts.md](docs/artifacts.md) are sanitized examples in the verified live shape, not verbatim captures. The `failed` `get_job` body uses a placeholder identifier for the same reason.
