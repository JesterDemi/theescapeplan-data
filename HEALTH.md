# Data health

Checked 2026-12-12 22:18 UTC. Feed generated 2026-12-12 22:14 UTC.

- Passport dataset: 199 passports, dated 2026-02-17
- Overrides: 7, notices: 7 hand-written + 28 automatic, visa guides: 205
- Automatic entry-rule watch (UK gov change log): 202/202 countries read, 28 recent entry-rule changes
- Advisory feeds: US ok, UK ok, CA error: UND_ERR_CONNECT_TIMEOUT, AU HTTP 403
- Cost of living data: worldBank ok, eurostat ok, oecd down (kept last copy)
- Links checked: 477

## Needs attention

- **overrides**: Override cn-2026-gb-ca ends 2026-12-31 (19 days). Check whether the policy is being extended.
- **meta**: Schengen/ETIAS note last checked 2026-10-26. ETIAS start date may have been announced.
- **links**: Link check failed (HTTP 500): https://evisa.bj
- **links**: Link check failed (HTTP 404): https://oif.gov.hu/factsheets/residence-permit-for-guest-investor
- **links**: Link check failed (HTTP 404): https://oif.gov.hu/factsheets/white-card-residency-for-digital-nomads
- **links**: Link check failed (HTTP 522): https://www.inm.gob.hn/Ley_de_Migraciones_y_extranjeria_Honduras[1].pdf
- **links**: Link check failed (HTTP 404): http://naurugov.nr/about-nauru/visiting-nauru/visa-requirements.aspx
- **links**: Link check failed (HTTP 500): https://welcometoserbia.gov.rs/
- **links**: Link check failed (HTTP 500): https://welcometoserbia.gov.rs/d-visa-purpose-of-stay-ownership-of-real-estate
- **links**: Link check failed (HTTP 404): https://www.ics.gov.sc/permits/residence-permit
- **links**: Link check failed (HTTP 404): https://ics.gov.sc/permits/gainful-occupation-permit
- **links**: Link check failed (HTTP 404): https://ics.gov.sc/
- **links**: Link check failed (HTTP 404): https://www.saime.gob.ve/extranjeria-2-2/
- **advisories**: AU advisory feed: HTTP 403. The app falls back to cached/bundled levels; check whether the endpoint moved.

## Notes

- **costs**: Cost data source oecd could not be read today. The last good copy is still in the feed.
- **passports**: Passport dataset is 298 days old (dated 2026-02-17). Upstream has not refreshed; add overrides for any known rule changes.
- **links**: Could not connect from GitHub's servers (error: ECONNREFUSED): https://nomad.gov.ag/ui/ndrVisa.php. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ETIMEDOUT): https://mfa.gov.af/en/page/30189/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ECONNRESET): https://www.gov.br/mre/pt-br/assuntos/portal-consular/vistos/informacoes-sobre-vistos-para-estrangeiros-viajarem-ao-brasil. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.npra.gov.bh/en/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.npra.gov.bh/en/services/visas-residence-permit/residence-permits-services/golden-residency/golden-residence-permit-employedretired-foreigner-residing-in-bahrain/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ETIMEDOUT): https://www.mfa.gov.dz. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.migracion.gob.bo. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.doi.gov.bt/?p=648. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://gov.bw/residency-and-work/residence-permit-application. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://evisacuba.cu/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://ipc.gov.cz/en/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://ipc.gov.cz/en/visa-and-residence-permit-types/third-country-nationals/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.nyidanmark.dk/en-GB. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.nyidanmark.dk/en-GB/You-want-to-apply. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://doj.gov.fm/justice/fsm_doi.html. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: fetch failed): https://evisa.mfa.ir/en/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: fetch failed): https://en.mfa.ir. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: fetch failed): https://www.evisa.gov.kh. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ETIMEDOUT): https://investlaos.gov.la/starting-a-business/one-stop-service/visa-stay-permit-card/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.evisa.gov.ge/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.nyidanmark.dk/en-GB/You-want-to-apply/The-Faroe-Islands-and-Greenland/Work-in-Greenland. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://ambdublino.esteri.it/en/servizi-consolari-e-visti/servizi-per-il-cittadino-straniero/visti/digital-nomad-visas/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://vistoperitalia.esteri.it/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.moi.gov.jo. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.visa.go.kr. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.k-eta.go.kr. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.hikorea.go.kr. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ETIMEDOUT): https://passport.govmu.org. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://igm.gov.md/en/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://invest.gov.md/en/qa-2/it-visa-program/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://invest.gov.md/en/qa-2/digital-nomads/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://digitalnomads.gov.me/article/legal-status-for-nomads. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ETIMEDOUT): https://portal.moi.gov.qa/qatarvisas. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.senami.gov.mz/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://esd.imi.gov.my/portal/expatriates/myxpats/key-services/employment-pass/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://mha.gov.na/visa-and-permits-processing-time. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://eservices.mhaiss.gov.na/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ENOTFOUND): https://www.gov.tv. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://immigration.gov.ph/visas/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://vistos.mne.gov.pt/en/national-visas/general-information. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ENOTFOUND): https://m.mfa.uz/en/consular/visa/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ENOTFOUND): https://www.samoaimmigration.gov.ws/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ETIMEDOUT): https://www.tatnews.org/2026/09/thailand-introduces-new-30-day-and-15-day-visa-exemption-rules-from-15-september/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.diplomatie.gouv.sn/. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ETIMEDOUT): https://travel-europe.europa.eu/etias_en. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: ETIMEDOUT): https://travel-europe.europa.eu/ees_en. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.gov.sz/index.php/services-sp-22242747/visa. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://gov.sz/index.php/visit-eswatini/81-home-affairs/home-affairs/307-immigration. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://e-ikamet.goc.gov.tr. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.evisa.gov.tr. Usually a regional block; check it opens in a browser.
- **links**: Could not connect from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT): https://www.k-eta.go.kr/portal/board/viewboarddetail.do?bbsSn=299706. Usually a regional block; check it opens in a browser.
- **advisories**: CA advisory feed could not be reached from GitHub's servers (error: UND_ERR_CONNECT_TIMEOUT). Phones fetch it directly, so this is usually a block on GitHub's network.

## Automatic entry-info notices live in the app

- **BJ** (info): Official entry info for Benin was updated (Nov 4, 2026). Updated information about applying for a visa (see 'Visa requirements' on the 'Entry requirements' page).
- **BW** (info): Official entry info for Botswana was updated (Nov 6, 2026). Updated information about the documents needed when travelling with children (see 'Travelling with children' on the 'Entry requirements' page).
- **CI** (info): Official entry info for Côte d'Ivoire was updated (Nov 9, 2026). New information about Ebola screening and health declarations when arriving in country (‘Entry requirements’ page).
- **CM** (info): Official entry info for Cameroon was updated (Nov 6, 2026). New information about the introduction of health screening on arrival at Nsimalen International Airport and Douala International Airport ('Entry requirements' page).
- **CN** (warning): Official entry info for China was updated (Dec 2, 2026). Updated information about visa requirements, including the extension of the visa free policy for entry to China up until the end of 2028 ('Entry requirements' page).
- **EE** (info): Official entry info for Estonia was updated (Nov 30, 2026). New information about the closure of Estonia’s border with Russia and updated information about drone incidents (‘Entry requirements’ and ‘Safety and security’ pages).
- **GH** (warning): Official entry info for Ghana was updated (Dec 8, 2026). New information about electronic visa (e-visa) option ('Entry requirements' page).
- **GT** (info): Official entry info for Guatemala was updated (Nov 5, 2026). Updated information about visa requirements when travelling between Guatemala, El Salvador, Honduras and Nicaragua ('Entry requirements' page).
- **HN** (info): Official entry info for Honduras was updated (Nov 5, 2026). Updated information about visa requirements, including British citizens now being able to visit Honduras for up to 90 days without a visa ('Entry requirements' page).
- **JP** (warning): Official entry info for Japan was updated (Nov 30, 2026). Updated information about pre-registering for immigration clearance and customs declaration (see ‘Visa requirements’ on 'Entry requirements’ page).
- **KE** (info): Official entry info for Kenya was updated (Oct 28, 2026). Updated information about Ebola screening, with details of how to access automated health information and guidance from the Kenyan authorities (‘Entry requirements’ page).
- **KR** (warning): Official entry info for South Korea was updated (Dec 9, 2026). Updated information on K-ETA exemptions (‘Entry requirements’ page).
- **KZ** (info): Official entry info for Kazakhstan was updated (Oct 30, 2026). Updated information about Electronic Travel Authorisation (ETA) ('Entry requirements' page).
- **LR** (info): Official entry info for Liberia was updated (Nov 11, 2026). Updated information about heightened health screening measures for travellers arriving into Liberia (See 'Ebola screening' on the ‘Entry requirements’ page).
- **MD** (info): Official entry info for Moldova was updated (Nov 4, 2026). This travel advice has been reviewed for accuracy with changes made throughout, including updated information about visa requirements, land border crossings, entering Moldova from Ukraine, political situation, humanitarian support workers, crime, using cameras, money and taxi's ('Entry requirements' and 'Safety and security' pages).
- **MG** (info): Official entry info for Madagascar was updated (Nov 11, 2026). Updated information about Ebola including entry requirements and health screening (‘Entry requirements’ page).
- **MW** (info): Official entry info for Malawi was updated (Nov 26, 2026). Removal of polio as a vaccine requirement when entering Malawi ('Entry requirements' page).
- **MX** (info): Official entry info for Mexico was updated (Nov 24, 2026). Updated information about travelling with children (‘Entry requirements’ page).
- **NG** (info): Official entry info for Nigeria was updated (Nov 10, 2026). This travel advice has been reviewed for accuracy with changes made throughout, including on land borders, street and vehicle crime, withdrawing and exchanging money, financial scams, terrorism in Nigeria, kidnapping for ransom, transport risks, dangers at road checkpoints, taxis and buses, sea travel, swimming safety, North West Nigeria and South East and South South Nigeria (See ‘Entry requirements’, ‘Safety and security’ and ‘Regional risks’ pages).
- **NI** (info): Official entry info for Nicaragua was updated (Nov 5, 2026). Updated information on visa requirements when travelling between Nicaragua, El Salvador, Guatemala and Honduras ('Entry requirements' page).
- **SV** (info): Official entry info for El Salvador was updated (Nov 5, 2026). Updated information about visa requirements when travelling between El Salvador, Guatemala, Honduras and Nicaragua ('Entry requirements' page).
- **SZ** (info): Official entry info for Eswatini was updated (Nov 9, 2026). Updated information about visa requirements, LGBT+ travellers, road travel and conditions and the health risks you’ll face in Eswatini (‘Entry requirements’, ‘Safety and security’ and ‘Health’ pages).
- **TD** (info): Official entry info for Chad was updated (Nov 4, 2026). This travel advice has been reviewed for accuracy with changes made throughout, including updated information about applying for a visa, terrorism in Chad, terrorist kidnapping, political situation, robbery, protecting yourself and your belongings, Ramadan, driving standards and security, travelling outside N'Djamena, regional risks, health risks you may face in Chad, including Dengue and emergency numbers if your require police, ambulance or fire services ('Entry requirements', 'Safety and security', 'Regional risks', 'Health' and 'Getting help' pages).
- **TG** (info): Official entry info for Togo was updated (Nov 4, 2026). Updated information about applying for a visa (see 'Visa requirements' on the 'Entry requirements' page).
- **TT** (info): Official entry info for Trinidad and Tobago was updated (Nov 11, 2026). New information about Arrival/Departure card (‘Entry requirements’ page).
- **UG** (info): Official entry info for Uganda was updated (Oct 28, 2026). Updated information about precautionary measures around the Ebola outbreak in the region (‘Entry requirements’ and ‘Health’ pages).
- **US** (info): Official entry info for USA was updated (Oct 30, 2026). Updated information about Ebola (‘Entry requirements’ page).
- **VE** (info): Official entry info for Venezuela was updated (Nov 18, 2026). Updated information about documents you must show to immigration authorities upon arrival and the ban on any vaping device, including those that do not contain nicotine (‘Entry requirements’ page).
