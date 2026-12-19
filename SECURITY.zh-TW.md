# 安全政策

[English](SECURITY.md)

本政策適用於 [kahlali](https://github.com/kahlali) 組織內所有沒有自己 `SECURITY.md` 的 repo。容器映像（已知限制、發行簽章金鑰、SBOM）請見 [kahlali-container 的安全政策](https://github.com/kahlali/kahlali-container/blob/main/SECURITY.zh-TW.md)。

## 通報漏洞

請**不要**開公開 issue，改用私下通報：

- **優先：**GitHub 私密漏洞通報（受影響 repo 的 Security 分頁 →「Report a vulnerability」）。
- **沒有用 GitHub 的話：**寫信到 **security@kahlali.org**。目前沒有公開 PGP 金鑰；需要加密通訊的話，先寄一封不含細節的信告知，我們再安排。

請附上 repo、使用的版本（release tag 或 commit）、建置或執行方式、重現步驟與影響。**不要附密碼、私鑰或 token。**

處理方式：
- 每一份通報我們都會讀。Kahlali 由一個人維護，所以回覆、評估和修補都**不保證時間**。
- 我們會告訴你是否屬於範圍內，以及打算怎麼處理。
- 協調揭露：公開前請給最多 90 天；修補提前推出或已被利用時縮短。除非你不願意，會列名致謝。

## 受理流程

| 步驟 | 內容 |
|---|---|
| 1. 確認收到 | 告訴你我們讀到了。 |
| 2. 分級 | 重現、判斷範圍與嚴重度（CVSS v4.0），並告訴你結果。 |
| 3. 修補 | 如果我們修了，修補會放進之後的預覽版。發版沒有固定時程。 |
| 4. 公告 | 在受影響 repo 發 GitHub Security Advisory、release notes 註明，適用時申請 CVE；除非你不願意，會列名致謝 |

以上每一步都不保證時間。若漏洞**已被實際利用**，請在第一封信就說明：我們會先看它，必要時先公布緩解方式，再推出修補。

上游元件（AOSP、Mesa、主機 kernel…）的問題若影響映像，由我們向上游通報。某一版收錄了上游的修補時，會在 release notes 註明。

## 支援版本

- 修補（如果有）只放進每個 repo **最新的版本**（還沒有 release 的 repo 則是 `main` 分支），盡力處理；預覽期間**不承諾支援期**，也沒有固定的更新時程。
- 已部署產品的支援期與回應時間，由商業合約約定，這些 repo 不做承諾。

## 範圍

範圍內：Kahlali 各 repo 的程式碼（SDK、範例應用程式、移植包、主機工具），以及我們建置的容器映像。

**範圍外**，請向各自的維護者通報：
- 我們沒改過的上游專案（例如 AOSP、Gradle、Python 套件）；若影響 Kahlali 的版本也請告訴我們；
- 你執行 Kahlali 的主機作業系統與容器執行環境；
- 你自己的應用程式，以及你自行修改過的建置。

這些 repo 的軟體依各自授權不提供擔保；本政策說明我們如何處理通報，不是支援承諾。
