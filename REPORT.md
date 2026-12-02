# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Dang Nguyen Nhat Minh · **MSSV:** 2A202604118 · **Provider / model:** Gemini API qua client `openai`, `gemini-3.5-flash-lite` cho cả fast và strong.

## 0. Đọc repo (mục 0.1)

1. Sáu hệ thống được đánh giá trên cùng 25 câu hỏi, dùng cùng cấu hình mô hình và cùng quy tắc chấm điểm. Mỗi worker ghi số token vào bộ đếm riêng của thread. Khi worker hoàn thành, imap() dùng _merge() để cộng số token đó vào bộ đếm của thread gọi.
2. Mỗi trang lưu url, title, section, prev, next, links và symbols. Khi đọc tệp, read_page() cũng lấy slug từ tên tệp và giữ nội dung trong markdown. prev và next mô tả thứ tự điều hướng giữa các trang. links giúp agent đi theo liên kết và tạo cạnh LINKS_TO trong đồ thị. symbols cho biết các API được nhắc đến và được dùng để tạo cạnh MENTIONS.
3. Loại câu hỏi: `single_hop`, `multi_hop`, `cross_component`, `conflict`, `aggregation`, `unanswerable`. Tôi dự đoán flat RAG sẽ gặp khó nhất với câu hỏi multi_hop. Các từ khóa trong câu hỏi có thể giúp tìm được trang đầu tiên, nhưng bằng chứng để hoàn thành câu trả lời có thể nằm ở trang khác có ít từ khóa trùng với câu hỏi.

## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| about | 5 |
| basics | 8 |
| best-practices | 7 |
| examples | 13 |
| features | 12 |
| graph-nexus | 3 |
| installing | 10 |
| integrations | 6 |
| site | 1 |
| timeline-js | 24 |
| timeline-react | 21 |
| **Tổng** | **110** |

- Ngắn nhất: `examples-teammessages` (105 ký tự).
- Dài nhất: `graph-nexus-timeline-js-api` (41.246 ký tự).
- Gần trùng: 16 cặp khác section với Jaccard ≥ 0,5 trên tập shingle 5 từ. Cặp `graph-nexus-timeline-js-handling-time` và `graph-nexus-timeline-react-handling-time` đạt 0,978.
- Symbol theo số trang: `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Chart.setProperties` (6), `Chart.expand` (6).

Hai trang handling-time của Timeline JS và Timeline React có độ tương đồng Jaccard 0,978, nên các chunk gần giống nhau từ hai trang có thể chiếm nhiều vị trí trong top-k. Điều đó làm giảm số nguồn khác nhau mà mô hình nhận được và có thể khiến nó dùng nhầm hướng dẫn cho phiên bản JS hoặc React. Khi câu trả lời cần kết hợp thông tin từ nhiều trang, việc thiếu một trang quan trọng có thể khiến câu trả lời không đầy đủ.

## 2. Chunking, BM25, flat RAG

So sánh BM25 trên 23 câu có trang gold. Mỗi ô trong bảng ghi số trang gold khác nhau xuất hiện trong 6 chunk đầu chia cho tổng số trang gold của câu đó.

| Câu | Trang gold | Fixed top-6 | Heading top-6 |
|---|---|---:|---:|
| q01 | `graph-nexus-integrations-webgl` | 1/1 | 1/1 |
| q06 | `graph-nexus-features-self-links`, `graph-nexus-features-graph-centrality` | 2/2 | 2/2 |
| q10 | `graph-nexus-features-3d-view`, `graph-nexus-basics-map-mode` | 1/2 | 1/2 |
| q11 | `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries` | 2/3 | 3/3 |
| q14 | `graph-nexus-timeline-react-migration`, `graph-nexus-timeline-js-migration` | 2/2 | 2/2 |
| q23 | `graph-nexus-about-performance`, `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | 3/3 | 3/3 |

- Có ít nhất một trang gold trong top-6: fixed 23/23, heading 23/23.
- Gold-page recall trung bình theo câu: fixed 92.0%, heading 93.5%. Chỉ số này cho thấy mỗi cách lấy được bao nhiêu trang cần thiết khi một câu có nhiều trang gold.
- Breadcrumb đưa tên trang và tên mục vào chunk, giúp BM25 khớp từ khóa ngay cả khi đoạn văn bên dưới không nhắc lại chủ đề. Tokenizer giữ tên API đầy đủ và tách các thành phần camelCase, giúp truy vấn khớp cả tên API lẫn các từ rời.

## 3. Agentic loop

| ID | Actions | Stop | Abstained | Calls A/F | Tokens A/F |
|---|---|---|---|---:|---:|
| q01 | initial search -> answer | sufficient | no | 2 / 1 | 970 / 613 |
| q24 | initial search -> search -> search -> search | no new evidence | yes | 4 / 1 | 4248 / 936 |
| q10 | initial search -> answer | sufficient | no | 2 / 1 | 1629 / 1180 |
| q11 | initial search -> answer | sufficient | no | 2 / 1 | 1442 / 907 |
| q14 | initial search -> answer | sufficient | no | 2 / 1 | 1972 / 1139 |
| q23 | initial search -> answer | sufficient | no | 2 / 1 | 1338 / 1174 |

- Trên 6 câu, agentic dùng thêm trung bình 1.33 lời gọi và 942 token mỗi câu so với flat.
- Đủ bằng chứng sau một bước: q01, q10, q11, q14, q23.
- `follow_links`: Gemini không chọn thao tác này trong 12 câu chạy thật. Trong kiểm tra offline với judge theo kịch bản, chuỗi thao tác là `follow_links(graph-nexus-about-performance)` -> `open_page(graph-nexus-api)` -> `answer`. Cả hai tool đều bổ sung bằng chứng từ corpus.

## 4. Compiled wiki

> CONFLICT: PDF export needs no dependency and is built into Nexus [graph-nexus-features-pdf-export] vs PDF export uses PDFKit and can also use SVG-to-PDFKit [graph-nexus-integrations-third-party-libraries].

- Kiểm tra nguồn: trang PDF export nói trình ghi PDF có sẵn và không cần cài hoặc import thêm. Trang third-party libraries nói PDF export dùng PDFKit và có thể dùng SVG-to-PDFKit. Trang security còn ghi rõ phải import PDFKit.
- Index: 110 trang, 22 chủ đề, 16 trang gần trùng, 21 dòng cảnh báo.
- Chi phí ước tính: 132 lời gọi, 183,787 token vào, 40,546 token ra, 0.1565 USD theo đơn giá cấu hình.

## 5. Knowledge graph

- 690 node, 2416 cạnh. Symbol 266, Page 110, Option 78, Feature 57, Object 54, Library 30, Method 27, Value 27, Component 17, Section 11, Event 8, Mode 5.
- derived (836 cạnh): MENTIONED_IN 478, RELATED 358.
- deterministic (1242 cạnh): IN_SECTION 110, LINKS_TO 347, MEMBER_OF 256, MENTIONS 434, NEXT 95.
- llm (338 cạnh): ALTERNATIVE_TO 9, CONFIGURED_BY 119, DEFAULT_IS 36, IGNORES 5, INCOMPATIBLE_WITH 8, PART_OF 79, REPLACED_BY 6, REQUIRES 76.
- Triple: giữ 338/340, loại do sai ontology 1/340 (0.29%) và sai evidence 1/340 (0.29%).
- Chi phí index ước tính: 0.1061 USD, 110 lời gọi.
- Ba triple hữu ích:
  - `map mode` → `INCOMPATIBLE_WITH` → `3D View` [graph-nexus-features-3d-view].
  - `map mode` → `REQUIRES` → `Leaflet.js` [graph-nexus-basics-map-mode].
  - `PDF export` → `REQUIRES` → `PDFKit` [graph-nexus-integrations-third-party-libraries].
- Triple sai lọt qua: `circle` → `DEFAULT_IS` → `shape` [graph-nexus-basics-combos]. Nguồn nói `shape` mặc định là `circle`; triple đã đảo chiều quan hệ. Bộ lọc kiểm tra ontology và độ trùng từ, nên vẫn chấp nhận evidence cho quan hệ bị đảo.
- 76 triple được giữ có evidence không khớp nguyên văn sau khi chuẩn hóa khoảng trắng và chữ hoa/thường.

## 6. GraphRAG

- `q11`: Flat top-6 và GraphRAG đều đưa 3/3 trang gold vào context: `graph-nexus-about-security`, `graph-nexus-features-pdf-export` và `graph-nexus-integrations-third-party-libraries`. Ba trang khác trong flat top-6 là `graph-nexus-basics-architecture`, `graph-nexus` và `graph-nexus-features-chart-export`.
- Có hub cutoff: 142 node, 322 cạnh, 51 trang được duyệt. Bỏ cutoff: 234 node, 547 cạnh, 88 trang. Context cuối cùng giống hệt nhau (9.247 ký tự), nên dùng chung một lần sinh câu trả lời.
- Flat và GraphRAG đều kết luận phải import PDFKit, bỏ sót tuyên bố của trang PDF export rằng trình ghi PDF đã được tích hợp. Trường hợp này có page recall 100% nhưng câu trả lời vẫn thiếu bằng chứng mâu thuẫn.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 28% | 0% | 11.99 | 1.0 | 41 / 75 | 0.0002 | 0 |
| flat | 96% | 93% | 9.96 | 1.0 | 1057 / 66 | 0.0005 | 0 |
| agentic | 92% | 92% | 14.56 | 2.1 | 1793 / 89 | 0.0008 | 0 |
| wiki | 68% | 100% | 12.87 | 1.0 | 1991 / 39 | 0.0007 | 0 |
| graph | 76% | 92% | 10.97 | 1.0 | 2416 / 47 | 0.0008 | 0 |
| hybrid | 88% | 98% | 6.24 | 1.0 | 2535 / 58 | 0.0009 | 0 |

- **Theo loại câu:** `flat` và `agentic` đồng hạng ở aggregation (75%); ở `q07`, flat nêu đúng PageRank và eigencentrality nhưng thiếu betweenness. Wiki đứng đầu conflict (100%): ở `q11`, wiki nêu cả hai phía của mâu thuẫn PDFKit, còn flat và GraphRAG chỉ chọn một phía. Cross-component: flat, agentic và hybrid đồng hạng (100%). Multi-hop: flat, agentic và wiki đồng hạng (100%). Single-hop: flat đứng đầu (100%). Năm hệ thống có truy hồi đều đạt 100% ở hai câu unanswerable.
- **Recall và accuracy:** Wiki có recall 100% nhưng accuracy chỉ 68%. Chẳng hạn, `q04` có recall 100% và điểm 0; việc một trang gold được dẫn trong context chưa cho biết đoạn trích có đủ chi tiết để trả lời. `q11` cũng cho thấy flat và graph có recall 100% nhưng chỉ đạt 0,5.
- **Hòa vốn:** So với flat ($0.000482/câu), lấy chi phí index chia cho phần tiết kiệm mỗi câu khi phần tiết kiệm dương. `wiki` $0.000695/câu, index $0.1565: không hòa vốn ở mức chi phí quan sát được; `graph` $0.000842/câu, index $0.1061: không hòa vốn ở mức chi phí quan sát được; `hybrid` $0.000905/câu, index $0.1061: không hòa vốn ở mức chi phí quan sát được (dùng chung index graph). Chi phí là ước tính theo đơn giá cấu hình; chi phí judge không nằm trong chi phí trả lời.
- **Bootstrap theo cặp:** Lấy mẫu lại 25 câu có hoàn lại, 1.000 lần, dùng cùng bộ câu cho hai hệ thống ở mỗi lần. Chênh lệch accuracy và khoảng tin cậy 95% so với flat: `wiki`: -28.0 điểm %, KTC [-48.0, -12.0]; `graph`: -20.0 điểm %, KTC [-36.0, -8.0]; `hybrid`: -8.0 điểm %, KTC [-18.0, +0.0]. Khoảng chứa 0 chưa đủ để kết luận có chênh lệch trong phép so sánh này.
- **Giới hạn:** Có 25 câu và chỉ một lần chạy mỗi cặp hệ thống–câu hỏi; conflict chỉ có một câu. Benchmark được tiếp tục sau khi đổi dự án Gemini nhưng giữ nguyên model. Latency chịu ảnh hưởng của cache và khoảng chờ giữa các yêu cầu, nên không dùng để xếp hạng tốc độ triển khai.

<!-- judge-audit:start -->
### Kiểm tra chấm điểm

| Hệ thống/câu | Soát tay | Judge | Lý do |
|---|---:|---:|---|
| flat/q01 | 1 | 1 | Nêu đúng hàm `GraphNexus.webGLSupport()`. |
| flat/q07 | 0.5 | 0.5 | Đúng về PageRank và eigencentrality, thiếu betweenness. |
| wiki/q11 | 1 | 1 | Nêu rõ mâu thuẫn PDFKit và dẫn hai nguồn. |
| agentic/q13 | 0 | 0 | Từ chối trả lời một câu có đáp án. |
| agentic/q24 | 1 | 1 | Từ chối đúng vì tài liệu không nêu giá. |

Đồng ý 5/5 trên mẫu kiểm tra. Mẫu chỉ gồm năm câu trả lời. Dùng cùng mô hình để sinh và chấm có thể thiên vị theo cách diễn đạt hoặc độ dài.
<!-- judge-audit:end -->

## 8. Khuyến nghị

Với bộ tài liệu SDK này, tôi chọn flat RAG làm mặc định vì đạt 96% accuracy và có chi phí mỗi câu thấp nhất trong các hệ thống có truy hồi. Tôi sẽ thử wiki ở nhóm câu hỏi về mâu thuẫn tài liệu vì wiki là hệ thống duy nhất ghi nhận đúng hai phía ở `q11`; cần thêm câu conflict để kiểm chứng. Tôi chỉ cân nhắc triển khai graph hoặc hybrid sau khi có thêm bài kiểm tra cho các truy vấn cần liên kết nhiều thực thể và thấy lợi ích đủ bù chi phí lập chỉ mục.
