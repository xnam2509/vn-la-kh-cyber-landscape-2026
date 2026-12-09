# Toàn cảnh an ninh mạng Đông Dương năm 2026 | Indochina Cybersecurity Landscape 2026

[Tiếng Việt](#tiếng-việt) | [English](#english) | Trang web / Website: https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/

---

## Tiếng Việt

### Giới thiệu

Báo cáo tổng hợp số liệu và sự kiện an ninh mạng công khai năm 2026 tại Việt Nam, Lào và Campuchia, lấy các nước Đông Nam Á khác làm so sánh. Dữ liệu đến ngày 08/12/2026.

Trang web song ngữ: https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/

### Mục lục báo cáo

- [1. Executive Summary](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s1)
- [2. Khung pháp lý an ninh mạng, dữ liệu cá nhân và AI](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s2)
- [3. Các con số trong năm 2026](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s3)
- [4. Việt Nam](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s4)
- [5. Lào và Campuchia](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s5)
- [6. Bối cảnh Đông Nam Á](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s6)
- [7. Tác động theo ngành](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s7)
- [8. Lỗ hổng bị khai thác trong năm ở sản phẩm của các hãng được chọn](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s8)
- [9. Nhóm tấn công và kỹ thuật](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s9)
- [10. Xu thế công nghệ liên quan](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s10)
- [11. Dự báo xu thế 2027](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-s11)
- [Miễn trừ trách nhiệm](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-mien-tru)
- [Phụ lục. Nguồn tham khảo](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-phu-luc)

### Tệp tải

| Tệp | Ngôn ngữ | Định dạng |
|---|---|---|
| [downloads/bao-cao-toan-canh-an-ninh-mang-dong-duong-2026_vi.pdf](downloads/bao-cao-toan-canh-an-ninh-mang-dong-duong-2026_vi.pdf) | Tiếng Việt | PDF |
| [downloads/indochina-cybersecurity-landscape-2026_en.pdf](downloads/indochina-cybersecurity-landscape-2026_en.pdf) | English | PDF |

### Nguồn dữ liệu chính

- Ransomware.live, API v2 countryvictims, tải 08/12/2026. Source: Ransomware.live (https://www.ransomware.live).
- CISA, Known Exploited Vulnerabilities Catalog, phiên bản 2026.12.07 (https://www.cisa.gov/known-exploited-vulnerabilities-catalog).
- Các báo cáo công khai của hãng bảo mật, cơ quan nhà nước, CERT và báo chí. Danh mục đầy đủ: [Phụ lục. Nguồn tham khảo](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#vi-phu-luc).

### Phương pháp

Ransomware. Dữ liệu tải bằng script từ API ransomware.live (`/v2/countryvictims/<mã nước>`) cho 08 nước (VN, LA, KH, MY, TH, SG, ID, PH) ngày 08/12/2026. Kỳ đếm là 01/01/2026 đến 08/12/2026 theo trường ngày phát hiện (discovered). Đơn vị đếm là tin đăng; số tổ chức sau khử trùng theo tên miền (hoặc tên khi không có tên miền). Số tin đăng và nhãn ngành, nhãn nước do ransomware.live gán. Danh sách nạn nhân là tuyên bố của nhóm tấn công, chưa được tổ chức bị nêu tên xác nhận. Source: Ransomware.live (https://www.ransomware.live).

KEV. Tải tệp JSON của CISA ngày 08/12/2026, phiên bản danh mục 2026.12.07 (phát hành 07/12/2026, tổng 1.815 mục). Lọc theo ngày thêm vào (dateAdded) từ 01/01/2026 đến 08/12/2026: 331 lỗ hổng. Các hãng được chọn theo mức phổ biến của sản phẩm tại doanh nghiệp và cơ quan trong khu vực: Microsoft, Cisco, Fortinet, Palo Alto Networks, Ivanti, Citrix, Broadcom (VMware), Check Point, SonicWall, F5, PHP, GitLab, BeyondTrust, Oracle, SAP, Apple, Google, Adobe, Linux, Atlassian, WordPress, Apache, Red Hat, Zyxel, Synacor (Zimbra) và HPE (Juniper). Tiêu chí là chọn theo mức phổ biến của sản phẩm tại doanh nghiệp và cơ quan trong khu vực, theo phán đoán của người biên soạn, chưa có số liệu triển khai theo nước. Bảng 15 chọn theo vai trò sản phẩm (quản trị từ xa, hosting, công cụ phát triển, nền tảng AI).

Sự cố, rò rỉ, lừa đảo, APT và xu thế. Tổng hợp từ báo chí bảo mật và kinh tế, báo cáo công khai của hãng và cơ quan, trang CSA Singapore, CamCERT, LaoCERT và VNCERT. Mỗi số liệu ghi nguồn và kỳ. Khi các nguồn cho số liệu khác nhau, báo cáo nêu cả hai, không lấy trung bình. Tin X.com chỉ dùng làm tín hiệu và phải có nguồn gốc ngoài X; tin Ocean Edu truy về X.com nên xếp độ tin cậy thấp. Dự báo ghi ai lập và năm lập.

Giới hạn dữ liệu:

- Số đếm Lào loại 02 trong 04 tin gắn mã LA (LA Woodworks, laxai.com) vì tên và tên miền gợi ý tổ chức ngoài Lào; việc loại dựa trên tên, chưa kiểm hồ sơ pháp nhân. Tổng 08 nước tính sau khi loại (456 tin).
- Trang vncert.vn/hoat-dong không hiển thị mục nào tại ngày kiểm 08/12/2026; tin về VNCERT và A05 trong báo cáo lấy từ báo chí.
- Ransomware.live đếm tuyên bố của nhóm tấn công; một tổ chức có thể bị đăng nhiều lần, mã nước và nhãn ngành có thể sai (ví dụ tin gắn mã LA nhưng tên gợi ý tổ chức ngoài Lào). Ngày phát hiện có thể muộn hơn ngày đăng và ngày tấn công.
- Số tin đăng của ransomware.live không thể hiện số vụ thực tế; nhiều nạn nhân không bị đăng, và nhiều tin đăng không có xác nhận.
- Số liệu của hãng bảo mật và hiệp hội dùng định nghĩa và phương pháp khác nhau, thường không công bố mẫu; không cộng gộp.
- Trường ransomware trong KEV cập nhật theo thời gian.
- Các trang của VNCERT, LaoCERT, CamCERT không cho đếm đầy đủ cảnh báo trong năm.
- Dữ liệu từ 09/12/2026 đến 31/12/2026 chưa có.
- Bài về báo cáo của hãng đọc qua trang công khai hoặc đoạn trích; báo cáo trả phí hoặc cần đăng ký không mở được toàn văn.

### Tuyên bố miễn trừ

Tài liệu này tổng hợp thông tin từ nguồn công khai đến ngày 08/12/2026, chỉ nhằm tham khảo; không phải tư vấn pháp lý, kỹ thuật hay đầu tư. Tên tổ chức được nêu lấy theo tuyên bố của nhóm tấn công hoặc nguồn tin đã dẫn, chưa được xác nhận độc lập, và không hàm ý tổ chức đó có lỗi hay đã bị xâm nhập thật. Người biên soạn không bảo đảm tính đầy đủ, chính xác hay cập nhật của thông tin. Số liệu thuộc về nguồn gốc công bố (Ransomware.live, CISA KEV và các nguồn đã dẫn); người đọc cần đối chiếu nguồn gốc trước khi sử dụng. Phần khung pháp lý tổng hợp văn bản đến ngày 08/12/2026, không phải tư vấn pháp lý; người đọc cần đối chiếu văn bản gốc và tham vấn chuyên gia pháp lý trước khi áp dụng cho trường hợp cụ thể.

### Ghi công

Nội dung là tổng hợp từ nguồn công khai. Số liệu thuộc về nguồn gốc công bố; khi sử dụng lại, nêu nguồn gốc của từng số liệu. Kho này không nêu quyền sở hữu của bất kỳ tổ chức nào đối với số liệu hay tên tổ chức được trích.

---

## English

### Overview

A compilation of public cybersecurity data and events in 2026 for Vietnam, Laos and Cambodia, with other Southeast Asian countries as a comparison. Data up to Dec 8, 2026.

Bilingual website: https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/

### Report contents

- [1. Executive Summary](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s1)
- [2. Legal Framework for Cybersecurity, Personal Data and AI](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s2)
- [3. 2026 in Numbers](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s3)
- [4. Vietnam](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s4)
- [5. Laos and Cambodia](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s5)
- [6. Southeast Asia Context](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s6)
- [7. Impact by Sector](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s7)
- [8. Exploited Vulnerabilities in Products of Selected Vendors](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s8)
- [9. Threat Groups and Techniques](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s9)
- [10. Related Technology Trends](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s10)
- [11. 2027 Trend Outlook](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-s11)
- [Disclaimer](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-disclaimer)
- [Appendix. References](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-appendix)

### Downloads

| File | Language | Format |
|---|---|---|
| [downloads/bao-cao-toan-canh-an-ninh-mang-dong-duong-2026_vi.pdf](downloads/bao-cao-toan-canh-an-ninh-mang-dong-duong-2026_vi.pdf) | Vietnamese | PDF |
| [downloads/indochina-cybersecurity-landscape-2026_en.pdf](downloads/indochina-cybersecurity-landscape-2026_en.pdf) | English | PDF |

### Main data sources

- Ransomware.live, API v2 countryvictims, downloaded Dec 8, 2026. Source: Ransomware.live (https://www.ransomware.live).
- CISA, Known Exploited Vulnerabilities Catalog, version 2026.12.07 (https://www.cisa.gov/known-exploited-vulnerabilities-catalog).
- Public reports from security vendors, government agencies, CERTs and news media. Full list: [Appendix. References](https://xnam2509.github.io/vn-la-kh-cyber-landscape-2026/#en-appendix).

### Methodology

Ransomware. Data was downloaded by script from the ransomware.live API (`/v2/countryvictims/<country code>`) for 08 countries (VN, LA, KH, MY, TH, SG, ID, PH) on Dec 8, 2026. The counting period is Jan 1, 2026 to Dec 8, 2026 by the discovery date field (discovered). The counting unit is the post; the deduplicated organization count is by domain name (or by name when there is no domain). Post counts, sector labels and country labels are assigned by ransomware.live. Victim lists are claims by the attacking groups and have not been confirmed by the named organizations. Source: Ransomware.live (https://www.ransomware.live).

KEV. The CISA JSON file was downloaded on Dec 8, 2026, catalog version 2026.12.07 (released Dec 7, 2026, 1,815 entries in total). Filtering by date added (dateAdded) from Jan 1, 2026 to Dec 8, 2026 gives 331 vulnerabilities. The vendors were chosen by how widespread their products are in enterprises and agencies in the region: Microsoft, Cisco, Fortinet, Palo Alto Networks, Ivanti, Citrix, Broadcom (VMware), Check Point, SonicWall, F5, PHP, GitLab, BeyondTrust, Oracle, SAP, Apple, Google, Adobe, Linux, Atlassian, WordPress, Apache, Red Hat, Zyxel, Synacor (Zimbra) and HPE (Juniper). The criterion is how widespread the products are in enterprises and agencies in the region, as judged by the compiler; there is no deployment data by country. Table 15 is organized by product role (remote administration, hosting, development tools, AI platforms).

Incidents, leaks, fraud, APTs and trends. Compiled from security and business press, public reports from vendors and agencies, and the pages of CSA Singapore, CamCERT, LaoCERT and VNCERT. Each figure states its source and period. Where sources give different figures, the report states both and does not average them. X.com posts are used only as signals and must have an origin outside X; the Ocean Edu report traces back to X.com and is therefore rated low confidence. Forecasts state who prepared them and the year.

Data limits:

- The Laos count excludes 02 of the 04 posts tagged LA (LA Woodworks, laxai.com) because the names and domains suggest organizations outside Laos; the exclusion is based on names, and legal-entity records were not checked. The 8-country total is calculated after the exclusion (456 posts).
- The page vncert.vn/hoat-dong showed no entries on the check date, Dec 8, 2026; reports on VNCERT and A05 in this report come from the press.
- Ransomware.live counts claims by attacking groups; an organization may be posted several times, and country codes and sector labels may be wrong (for example, a post tagged LA whose name suggests an organization outside Laos). The discovery date may be later than the posting date and the attack date.
- Ransomware.live post counts do not represent the actual number of incidents; many victims are not posted, and many posts are unconfirmed.
- Figures from security vendors and associations use different definitions and methods and often do not publish their samples; they are not added together.
- The ransomware field in KEV is updated over time.
- The pages of VNCERT, LaoCERT and CamCERT do not allow a full count of the year's alerts.
- Data from Dec 9, 2026 to Dec 31, 2026 is not yet available.
- Vendor reports were read through public pages or excerpts; paid or registration-gated reports could not be opened in full.

### Disclaimer

This document compiles information from public sources up to Dec 8, 2026 and is for reference only; it is not legal, technical or investment advice. Organization names are taken from claims by attacking groups or the cited news sources, have not been independently confirmed, and do not imply that the organization is at fault or was actually compromised. The compiler does not guarantee the completeness, accuracy or currency of the information. Figures belong to their original sources (Ransomware.live, CISA KEV and the other cited sources); readers should check the original source before use. The legal framework section compiles instruments as of Dec 8, 2026, is not legal advice, and readers should check the original texts and consult a legal professional before applying it to a specific case.

### Credits

The content is a compilation of public sources. Figures belong to their original publishers; when reusing them, cite the original source of each figure. This repository does not claim ownership by any organization over the figures or organization names cited.
