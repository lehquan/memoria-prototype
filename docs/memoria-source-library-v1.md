# Memoria Source Library v1.0 — Thư viện nguồn tư liệu

Quân đề xuất 23/12/2026. Danh sách nguồn được phép dùng khi AI nghiên cứu, thu thập dữ liệu và viết nội dung cho Memoria. Mọi dữ kiện xuất bản phải trả lời được: thông tin đến từ đâu, bằng chứng nào chứng minh, ai phê duyệt.

## 5 nhóm nguồn
1. Structured Data — dữ liệu có cấu trúc xây database: Wikidata + Query Service (SPARQL), DBpedia, GeoNames, Getty Vocabularies, Pleiades, OpenHistoricalMap. Bản ghi nhập từ Wikidata mặc định trạng thái Unverified.
2. Encyclopedia — tra cứu/xác minh: Britannica, World History Encyclopedia, Oxford Reference, Canadian Encyclopedia, Australian Dictionary of Biography, Oxford DNB, Encyclopedia Iranica, Stanford Encyclopedia of Philosophy, Wikipedia (khám phá + lần theo References).
3. Academic Research: Google Scholar (công cụ tìm, trích dẫn bài cụ thể), JSTOR, Cambridge Core, Oxford Academic, Project MUSE, DOAJ, DOAB, Internet Archive, HathiTrust, UNESCO Digital Library; The Cambridge World History; UNESCO General History of Africa.
4. Primary Sources quốc tế: Library of Congress, National Archives (US/UK), British Library, Gallica–BnF, Bundesarchiv, Europeana, National Diet Library, JACAR, National Institute of Korean History, Joseon Wangjo Sillok, Academia Sinica, Trove, UN Digital Library. Tài liệu gốc vẫn có thể thiên kiến/tuyên truyền — đối chiếu nghiên cứu hiện đại.
5. Visual Archives: Met Open Access (CC0, API/CSV), Smithsonian Open Access + 3D, Wikimedia Commons, Europeana, Rijksmuseum, Art Institute of Chicago, Cleveland Museum of Art, LOC Prints & Photographs, Getty Open Content, Gallica, British Museum, Wellcome Collection, DPLA, NYPL Digital Collections.

## Nguồn Việt Nam ưu tiên
Trung tâm Lưu trữ quốc gia I (Châu bản triều Nguyễn), Bảo tàng Lịch sử Quốc gia, Thư viện Hán Nôm số (Nom Foundation), Tạp chí Nghiên cứu Lịch sử, Thư viện Quốc gia Việt Nam, Vietnam Journals Online, Gallica Presse Indochinoise, Vietnam Center and Archive (Texas Tech), FRUS Office of the Historian.
Bộ sử tham khảo: Đại Việt sử ký toàn thư, Đại Việt sử lược, Đại Nam thực lục, Khâm định Việt sử thông giám cương mục, Đại Nam nhất thống chí, Hoàng Lê nhất thống chí, Phủ biên tạp lục, Gia Định thành thông chí. Database lưu bản dịch, người dịch, NXB, năm, quyển, trang.

## Bản đồ lịch sử
David Rumsey, OldMapsOnline, LOC Maps, Pleiades, OpenHistoricalMap, World Historical Gazetteer, Stanford ORBIS.

## On This Day
LOC Today in History, Britannica On This Day, OnThisDay.com, History This Day in History, Wikipedia Days of the Year, Wikidata Query Service.

## Chính sách giấy phép hình ảnh
CC0/Public Domain (xác minh): ưu tiên. CC BY: dùng kèm ghi công. CC BY-SA: kiểm tra share-alike. CC BY-NC/CC BY-ND: tránh/kiểm tra kỹ cho thương mại/chỉnh sửa. All Rights Reserved: chờ cấp phép. Unknown: không xuất bản. Kiểm tra từng tài nguyên cụ thể.

## Memoria Source Standard v1.0
S1 Primary (bằng chứng trực tiếp) · S2 Academic · S3 Institutional (bảo tàng/thư viện) · S4 Editorial (Britannica/WHE) · S5 Discovery (Wikipedia/Wikidata/OnThisDay) · S6 Unverified (blog thiếu nguồn, mạng xã hội, AI — không làm bằng chứng độc lập). Phân loại theo tài liệu, không theo website.

Điều kiện xuất bản: sự kiện thường 2 nguồn độc lập, ≥1 nguồn S1–S3; tiểu sử ≥2; bài chuyên sâu ≥3 có học thuật; tranh cãi trình bày nhiều góc nhìn; trích dẫn truy xuất tài liệu + vị trí; số liệu thương vong ghi nguồn/phương pháp/khoảng ước tính; hình ảnh có xuất xứ + quyền sử dụng xác minh. Nguồn độc lập thật — sao chép cùng sai sót không tính.

## Database quản lý nguồn
- Source Providers: Provider ID, Name, Website, Country, Type, API, Default Classification, Review Status, AI Research Allowed.
- References: Reference ID, Provider, Title, Author, Publication Date, Original Language, URL, DOI/ISBN, Volume/Page, Accessed At, Classification S1–S6, Verified By, Verification Status.
- Citations: liên kết từng Claim với Reference + Status (Verified/Pending/Disputed/Unverified).

## 10 nguồn bắt đầu
Wikidata, Britannica, World History Encyclopedia, Google Scholar, Library of Congress, The Met, Smithsonian, Wikimedia Commons, Gallica, Bảo tàng Lịch sử Quốc gia.

## Quy trình
Wikidata → Candidate Database → AI Research (Academic + Primary + Encyclopedias) → Fact Verification → Editorial Draft (+ Visual Archives → Image Rights Review) → Memoria Studio → Quân kiểm duyệt → Publish / Revision / Archive.

## Bổ sung của Muse (23/12/2026, chờ Quân duyệt)
- Nguồn Trung Quốc cho chiến tranh Việt–Trung: Nguyên sử, Minh thực lục, Thanh thực lục (Academia Sinica / Chinese Text Project) — Bạch Đằng 1288 đã cần Nguyên sử.
- EFEO (École française d'Extrême-Orient) và ANOM (Archives nationales d'outre-mer) cho Đông Dương thuộc Pháp, bổ sung Gallica.
- Khảo cổ: Viện Khảo cổ học, tạp chí Khảo cổ học — bãi cọc Cao Quỳ/Yên Giang là ví dụ.
- Wikidata tiếng Việt thưa và lệch: dùng khởi tạo ứng viên, không dùng làm xương sống dữ kiện Việt Nam; xương sống là danh sách sự kiện tự biên tập + nguồn S1–S3.
- Britannica/Oxford/JSTOR trả phí và điều khoản cấm scrape: dùng tra cứu thủ công, không tự động thu thập hàng loạt.

## Cập nhật v1.1 — Quân duyệt 23/12/2026
- Bổ sung sử liệu Trung Quốc: Hán thư, Hậu Hán thư, Tam quốc chí, Tống sử, Nguyên sử, Minh thực lục, Minh sử, Thanh thực lục, Thanh sử cảo, An Nam chí lược; platform Academia Sinica, Chinese Text Project, Scripta Sinica, Shidian Guji, Chinese Wikisource (đối chiếu ấn bản). Lưu nguyên văn Hán tự + bản dịch + chú giải song song.
- Đông Dương thuộc Pháp: EFEO + Photothèque (~296.000 ảnh, ưu tiên hàng đầu cho hình ảnh), ANOM, Gallica, Persée.
- Khảo cổ Việt Nam: Viện Khảo cổ học, Tạp chí Khảo cổ học, báo cáo khai quật, kỷ yếu Những phát hiện mới, hồ sơ di tích/giám định niên đại; loại bằng chứng riêng Archaeological Evidence.
- Wikidata chỉ là nguồn ứng viên (Unverified), không phải xương sống lịch sử Việt Nam; lịch sử Việt Nam dùng danh mục tự biên tập + S1–S3.
- Tự động hóa: Automatic Import chỉ Wikidata, Met CC0, Smithsonian CC0; Conditional (API + kiểm tra quyền từng tài nguyên) LOC, Gallica, Europeana, Wikimedia Commons; Manual EFEO, ANOM, Britannica, Oxford, JSTOR, sử liệu Việt Nam. Có API ≠ quyền tái sử dụng.
- Schema bổ sung: Source Access & Licensing (accessType, apiAvailable, automationPolicy, metadata/content/mediaLicense, commercialUse, termsUrl, termsReviewedAt); Historical Claims (claimType Fact/Estimate/Calculation/Interpretation/Hypothesis, originalText, translatedText, sourceLocator, derivation, evidenceScope, verificationStatus); Citation Relationship (supports/contradicts/partiallySupports/providesContext/derivedFrom/alternativeInterpretation).
- Ví dụ chuẩn: 92.000 quân Nguyên sử quyển 209 là tổng điều động (1.000 tân phụ + 70.000 Mông/Hán + 6.000 Vân Nam + 15.000 quân Lê) — Calculation, không phải quân số tại Bạch Đằng. Cao Quỳ tách Observation/Measurement/Scientific Dating/Interpretation/Hypothesis.
