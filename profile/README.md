# 業務×AIの公開デモ集

業務の流れにAIを組み込むと、どこまで任せられて、どこで人が確かめるのか。
架空の会社・データを題材に、実際に動くデモとして公開しています。

- 生成AIを使った業務の自動化（Claude API など）と、ルールやコードで決める部分の分け方
- Python・PHP（Laravel）での業務システム・Webアプリ、API連携
- AWSでの構築と運用

どのデモも、AIが下書きや候補を作り、最終的な確認・判断は人が行う形にしています。
開発には Claude Code と OpenAI Codex を使っています。

## 公開しているデモ

| リポジトリ | 内容 |
|---|---|
| [support-faq-rag](https://github.com/gishi-dev/support-faq-rag) | 製品のマニュアルやFAQをもとに、問い合わせへ根拠付きで答えるAIチャット。資料にないことは推測せず窓口へ案内し、答えられなかった質問をFAQ追加の候補として記録します。 |
| [inquiry-triage](https://github.com/gishi-dev/inquiry-triage) | 問い合わせメールを、AIが分類・緊急度・担当に仕分け、社内の対応方針に沿った返信の下書きまで用意するツール。送信は担当者が確認してから行います。 |
| [rule-evaluation](https://github.com/gishi-dev/rule-evaluation) | 多拠点の実績データを集計し、基準値・例外条件などのルールに沿って評価の算出と対象者の抽出を行う仕組み。ルールは担当者が画面で直せ、すべての評価に算出根拠が残ります。 |
| [procurement-navigator](https://github.com/gishi-dev/procurement-navigator) | 10社の架空の仕入先をブラウザで巡り、価格・在庫・納期を比較する調達ナビ。Jevが次の操作を選び、コードが金額と条件を比較します。発注先の確定は担当者が行い、注文機能は含みません。 |
| [document-reconciliation](https://github.com/gishi-dev/document-reconciliation) | 日本語の請求書・納品書PDFをローカルOCRで読み取り、台帳と照合する書類デモ。元ページを見ながら人が候補を修正・確認し、確認済みの結果だけをExcelへ出力します。生成AIは使っていません。 |
| [suspicious-email-review](https://github.com/gishi-dev/suspicious-email-review) | 架空のメール20通を、AIが付けた分類候補・理由・不足情報と並べ、人の確認待ちに渡すデモ。口座変更や認証コードの要求などを人が原文と業務記録で確かめ、理由を付けて判断履歴に残します。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [incident-notes-review](https://github.com/gishi-dev/incident-notes-review) | 架空の事故の初動メモを、AIの整理候補と原文・照合資料で並べて確かめるデモ。人が数や時刻の訂正を採るか決め、食い違いや確認事項が残るものは次の担当と期限を付けて確認待ちに残します。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [settings-ledger-review](https://github.com/gishi-dev/settings-ledger-review) | 架空の設定台帳を、AIが社内基準と比べて「正常・要確認・情報不足」の候補に分けるデモ。人が原記録と照合して確定・修正・保留を選び、残った行に担当と期限を割り当てます。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [ledger-reconciliation](https://github.com/gishi-dev/ledger-reconciliation) | 架空の作業メモとタスク台帳を突き合わせ、担当・期限・状態の食い違いをAIが候補と質問にまとめるデモ。人が元の記録を見て採用・保留・除外を決め、台帳は書き換えずに変更案と確認待ちを残します。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [daily-notice-review](https://github.com/gishi-dev/daily-notice-review) | 架空の団体から届くお知らせを前日までの話題と比べ、AIが新しい話題・続報・再掲の候補を付けるデモ。人が原文と比較元を確かめて採用した項目だけで翌日の一覧を更新し、「更新なし」と「取得失敗」を分けて扱います。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [monthly-chart-review](https://github.com/gishi-dev/monthly-chart-review) | 架空の月次表から作ったグラフや説明文の数字を、コードが元のセルと式で再計算して並べるデモ。人が期間の定義・分母・単位・予測の根拠を確かめて承認・差し戻し・保留を決め、欠損の月は0として計算せず確認待ちにします。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [company-copy-review](https://github.com/gishi-dev/company-copy-review) | 架空の会社説明・料金の原稿を基準情報と照合するデモ。コードが税込・税別を換算して基準の番号と版に結び付け、AIが食い違いと判断材料不足の候補を示します。人が原文と基準を見て採用・修正依頼・保留を決め、未決定の事項は責任者への確認として残します。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [product-translation-backcheck](https://github.com/gishi-dev/product-translation-backcheck) | 架空の商品紹介文の英語案を、訳し戻しと直接の照合の2通りで仕様と照らし合わせるデモ。コードが数値・単位・仕様の版の違いを示し、人が仕様と英語の該当句を見て採用・差し戻し・保留を決めます。単位は換算せず、訳し戻しで補われた内容も候補として示します。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [sales-rehearsal-review](https://github.com/gishi-dev/sales-rehearsal-review) | 架空の商談練習の発言とAIの講評を、条件表と照らし合わせるデモ。人が元の発言と条件を見て講評を採用・差し戻し・保留し、存在しない番号を指す講評なども確かめて、振り返り票と次の練習を残します。人事評価には使わない前提です。保存済みのAI結果を再生するため、APIキーは不要です。 |
| [overseas-proposal-review](https://github.com/gishi-dev/overseas-proposal-review) | 架空の海外向け提案メール・資料と日本語訳を、仮説と未確定条件の準備表と照らし合わせるデモ。仮説の断定、未確定条件の確約、訳での留保の抜けを候補にし、人が採用・差し戻し・保留して送信前の確認票を作ります。送信の機能はありません。保存済みのAI候補を再生するため、APIキーは不要です。 |
| [paid-leave-review](https://github.com/gishi-dev/paid-leave-review) | 架空の年休明細から、年5日に算入する取得済みと確認待ちをコードで分けるデモ。時間単位は算入せず別記し、空欄や食い違いの行は0日として扱わず確認待ちに残します。人が根拠を見て確認済み・未解決と理由を記録します。法令上の判定は行いません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [operation-permission-review](https://github.com/gishi-dev/operation-permission-review) | 架空の顧客台帳への操作依頼から、AIが作った操作案を許可表と照らし合わせるデモ。項目・宛先・保存先が許可の範囲外や不足のものは保留にし、人が原文と照合し直して確認依頼の下書きを確定します。実際の操作・送信はせず、確定は模擬記録に残すだけです。保存済みのAIの構造化案を再生するため、APIキーは不要です。 |
| [stocktake-quantity-review](https://github.com/gishi-dev/stocktake-quantity-review) | 架空の棚卸しで、帳簿と実数の差を、入出庫の反映時点・保管場所・調整履歴と照らし合わせるデモ。同じ伝票の再掲や推測での補完を確認待ちにし、人が回答・保留して計算し直します。帳簿への書き戻しや調整はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [first-ai-workflow-selector](https://github.com/gishi-dev/first-ai-workflow-selector) | 架空の業務カードで、入力・確認・停止の条件と既存機能を照らし合わせ、最初にAIを試す1工程を選ぶデモ。条件が足りない業務は保留、既存機能で足りる業務はその候補とし、人が理由付きで1件だけ採用して試行計画を作ります。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [business-table-quality-review](https://github.com/gishi-dev/business-table-quality-review) | 架空の業務表で、欠損・古い記録・単位違い・重複を行ごとの確認理由として残すデモ。0や「日」の意味をコードが決めずに人が元記録で確かめ、比較に使える行だけを確認票に出します。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [slide-revision-scope-review](https://github.com/gishi-dev/slide-revision-scope-review) | 架空の資料の修正前後を要素IDで比べ、指示の範囲外の変更やページの追加・削除を確認待ちにするデモ。AIが区分の候補を付け、人が差分を開いて採否と理由を確定し、判断材料が足りない要素は依頼者への質問を残して差し戻し依頼の下書きを作ります。送信の機能はありません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [contract-renewal-clause-review](https://github.com/gishi-dev/contract-renewal-clause-review) | 架空の契約と覚書から、満了日と通知期限の候補を条項の根拠付きで出すデモ。管理表との食い違いは人が原文で確かめて修正案にし、覚書の適用が決まっていない契約は2通りの日付を並べたまま確認待ちにします。法的な判断はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [fixed-asset-evidence-review](https://github.com/gishi-dev/fixed-asset-evidence-review) | 架空の設備台帳と、所在・移動・廃棄の記録を資産番号と証拠の種類で照らし合わせるデモ。名前が同じ別の資産や、廃棄の予定・連絡しかない資産を確認待ちにし、人が根拠と足りない資料を確かめて確認票を出します。会計・税務の判断はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [food-delivery-condition-review](https://github.com/gishi-dev/food-delivery-condition-review) | 架空の食品の表示期限と、取引先ごとの納品条件を照らし合わせるデモ。条件の版・対象のロット・合意の有無をコードが確かめ、条件が欠けている・合意待ち・別の商品の条件を参照しているものは確認待ちにし、人が原文を見て確認票を出します。出荷の承認や法令・安全性の判断はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [return-condition-version-review](https://github.com/gishi-dev/return-condition-version-review) | 架空の通販の返品の申し出を、購入した時点の返品条件の版・商品の種類・申し出の理由で照らし合わせるデモ。版の境目、名入れの例外、破損と品違いの区別、資料が足りない注文を確認待ちにし、人が確認依頼と返信案の下書きを作ります。返信の送信や返金の約束はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [employment-certificate-review](https://github.com/gishi-dev/employment-certificate-review) | 架空の社員の就労証明書の下書きを、契約・月ごとの勤怠・制度の利用記録と欄ごとに照らし合わせるデモ。短時間勤務、契約の変更、月のずれ、資料が足りない欄を確認待ちにし、人が根拠を確かめて確認票を出します。資料のない値を0にせず、要件の判断や証明書の発行・提出はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [panel-quantity-source-review](https://github.com/gishi-dev/panel-quantity-source-review) | 架空の配置資料と見積依頼の数量を、版・ページ・図面番号・区画・注記で照らし合わせるデモ。区画やページの食い違い、再掲の重複、添付の不足、旧版にしかない記載を確認待ちにし、人が原資料を確かめて引き渡し表と確認依頼の下書きを出します。見積金額の算出や発注・送付はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [file-list-completeness-review](https://github.com/gishi-dev/file-list-completeness-review) | 架空の資料一覧を、台帳の件数・資料ID・続き・検索完了・版で照らし合わせるデモ。行数がそろっていても、IDの重複・不足・余分、続きあり、検索未完了、記録不明、版の混在を確認待ちにし、人が原記録を確かめて確認一覧と確認依頼の下書きを出します。資料の取得・取り直し・削除・通知はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [field-change-review](https://github.com/gishi-dev/field-change-review) | 架空の二つの商品台帳で同じ項目が変わったとき、変更日時だけで上書きせず、項目別の正本・承認・前回値・反映元IDで照らし合わせるデモ。両側の競合、承認不明、前回値の記録なし、同じ変更の再到着を保留にし、人が確認した変更だけを台帳のコピーへ項目単位で反映して、反映結果と保留の一覧を出します。実際の台帳の更新はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [document-stage-recovery](https://github.com/gishi-dev/document-stage-recovery) | 架空の書類の保存・通知・転記の履歴を、書類ID・版・受付番号で工程ごとに分けて照らし合わせるデモ。同名の別書類、旧版の完了の流用、移動だけの記録、履歴の欠落と結果不明を確認待ちにし、人が原記録を確かめて工程ごとの扱いと確認先を決め、引き継ぎ表を出します。保存・通知・転記の実行はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [account-offboarding-desk](https://github.com/gishi-dev/account-offboarding-desk) | 架空の会社の退職・異動の受付から、メール・ストレージ・会計の作業を社員IDで抽出し、人が対象と異動後の権限を承認して作業の報告を確かめるデモ。「作業済み」の申告だけでは閉じず、控え・確認者・変更後の状態・引継ぎがそろわない作業を確認待ちに残し、人が記録を補って完了と確認待ちの一覧を出します。実際のサービスの停止・削除はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [scs-evidence-planner](https://github.com/gishi-dev/scs-evidence-planner) | 架空の部品メーカーのSCS★3の準備で、適用範囲と確認項目ごとの根拠資料・不足を整理するデモ。規程・申告と実行記録を分け、未調査を対象外にせず、人が範囲と原本を確かめて担当と期限を付けた準備計画を出します。正式な自己評価・★の判定ではなく、IPAの様式も転載していません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [form-delivery-review](https://github.com/gishi-dev/form-delivery-review) | 架空の問い合わせフォームの納品前に、制作会社の確認記録を対象・方法・結果に分けるデモ。一文だけの記録や別の対象の記録を確認済みにせず、人が確認範囲と残る課題の担当・期限を決めて、受け入れ判断を記録します。安全の判定や第三者の診断ではなく、実在のサイトの点検もしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [phishing-response-desk](https://github.com/gishi-dev/phishing-response-desk) | 架空の会社で、不審メールの報告ごとに確認の経路と開いた後の対応を管理するデモ。メール内のリンクでの確認や「変更済み」の一言では完了にせず、周知の未返答者を追い、人が真偽と完了を判断して対応記録を出します。安全や被害の有無の判定ではなく、メールの解析・送信もしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [cloud-link-response-desk](https://github.com/gishi-dev/cloud-link-response-desk) | 架空の会社で、クラウドサービスの点検と連携の鍵の管理の分担を台帳にするデモ。未確認と未対応を分けて残し、業務担当を鍵の作業担当に埋めず、人が対応順・担当・期限と、連携先の公表を知った最初の1時間の確認メモを記録して書き出します。安全や漏えいの有無の判定ではなく、鍵の値も扱いません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [public-file-release-review](https://github.com/gishi-dev/public-file-release-review) | 架空の店舗の公開フォルダーのファイル一覧から、会員CSV・バックアップ・設定・作業メモなど公開場所に置くと困る種類を抽出するデモ。人が1件ずつ残す・移す・削除する・確認待ちを決め、担当・期限・制作会社への確認事項を記録して確認票を書き出します。公開サーバーの点検やファイルの中身の確認はしません。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [software-update-followup-desk](https://github.com/gishi-dev/software-update-followup-desk) | 架空の会社の端末と部品の台帳を修正情報と部品名で照合し、同梱ソフトの修正版の提供待ちを追うデモ。担当未確認と提供待ちを分けて残し、人が更新順・確認担当・次の確認日・待つ間の使い方を記録して、公開延期後の再確認とともに引き継ぎ票を書き出します。実機の版や設定ごとの影響の判定ではありません。 |
| [embedded-ai-policy-desk](https://github.com/gishi-dev/embedded-ai-policy-desk) | 架空の会社の業務ツール6件に組み込まれたAI機能ごとに、設定・AIに渡る範囲・処理事業者・通知先・止め方の未確認を欄ごとに出すデモ。人が止める・確かめる・条件付きで使うを根拠・担当・期限付きで記録し、処理先の変更の知らせで以前の判断を見直して点検票を書き出します。実サービスの設定や処理データの扱いを確かめた結果ではありません。 |
| [website-tag-inventory-review](https://github.com/gishi-dev/website-tag-inventory-review) | 架空のWebサイトのページ一覧とタグ台帳から、契約終了後・入力ページ上・入力内容がURLに入るページに載るタグと担当の空欄を欄ごとに出すデモ。人が外す・残す・確かめるを根拠・担当・期限付きで記録し、撤去の報告の後に掲載ページで外れたことを確かめた日を残して点検票を書き出します。実際のサイトのタグの動作や通信を確かめた結果ではありません。 |
| [password-reset-response-desk](https://github.com/gishi-dev/password-reset-response-desk) | 架空の会社の漏えい通知とアカウント台帳から、今日パスワードを変える行・制作会社に聞く行・社内で確かめる行を根拠の欄つきで出すデモ。人が担当・作業順・期限を記録し、模擬再設定の後に古い設定を見ている連携先を照合して、残件つきの対応表を書き出します。実際の再設定やログイン、連携の動作を確かめた結果ではありません。 |
| [sender-domain-authentication-review](https://github.com/gishi-dev/sender-domain-authentication-review) | 架空の会社の送信経路5種類の台帳・DNSの記録・認証結果から、DMARCを通らない経路・台帳にない送信元・集計レポートの担当の欠けを欄ごとに出すデモ。人が照会の担当・期限・根拠を記録し、事業者の回答と修正後の認証結果で再確認して、方針の移行を検討する条件がそろったかを残し、点検表を書き出します。実際のDNSの照会やメールの送受信を確かめた結果ではありません。 |
| [website-delivery-acceptance](https://github.com/gishi-dev/website-delivery-acceptance) | 架空の予約サイトの納品一覧・公開予定のファイル・模擬アカウント・エラー表示から、一覧にない設置時の見本・管理権限付きの試験用アカウント・診断情報の出るエラー表示を欄ごとに出すデモ。発注担当者が受け入れ・条件付き・差し戻しを根拠・担当・期限付きで記録し、再提出の証拠で再確認して、公開の判断と納品後の約束を残した受け入れ表を書き出します。実際のサーバーへの配置や公開側からの見え方を確かめた結果ではありません。 |
| [cyber-incident-tabletop](https://github.com/gishi-dev/cyber-incident-tabletop) | 架空の会社の受注システムの異常を8枚の状況カードでたどり、カードごとの次の行動と担当を初動手順の決まった欄と照合して、足りない欄をカード番号ごとに出すデモ。参加者が「手順に足す」「保守会社に聞く」「今回は扱わない」から扱いを選んで担当・期限付きで記録し、修正後の手順で同じカードを読み直して、訓練と手順の修正の記録を書き出します。実際の連絡の到達や復旧を確かめた結果ではありません。 |
| [device-self-assessment](https://github.com/gishi-dev/device-self-assessment) | 架空の会社の聞き取りメモと番号だけの端末一覧から、私物スマホを含む11台の記録を作り、自社診断の7項目ごとに回答の根拠と未確認の欄を出すデモ。「保存なし」と「未聞き取り」を区別し、人が回答と、すぐ直す・保守会社に聞く・社内で決めるを担当・期限付きで記録して、端末一覧と対応の一覧を書き出します。実際の端末の安全性や保守契約の範囲を確かめた結果ではありません。 |
| [app-permission-review](https://github.com/gishi-dev/app-permission-review) | 架空の会社の案件管理アプリで、役割ごとの権限表と、画面に出ない操作を含む14操作の記録（初版・修正後）を比べ、拒否のはずが通過した操作・未実施の操作・表に記載のない操作を区別して出すデモ。人が、アプリを直す・表を直す・今回は扱わないを理由・担当・期限付きで決め、再確認の結果と確認日を記録して、公開前の権限確認表を書き出します。実際のアプリの安全性を確かめた結果ではありません。 |
| [website-update-recovery](https://github.com/gishi-dev/website-update-recovery) | 架空の会社のサイトがバックアップの状態に戻った想定で、更新の記録6件と控えから確認する更新を抽出し、訂正前の案内・復旧後も残っている内容・控えに記載のない送信先を区別して出すデモ。人が、戻す・確認のみ・不要を理由・担当・順番・期限付きで決め、差分の承認と反映後の確認結果を記録して、復旧の記録を書き出します。記録していない変更やサーバーの安全、情報の漏えいを確かめた結果ではありません。 |
| [data-inventory-review](https://github.com/gishi-dev/data-inventory-review) | 架空の会社の聞き取りメモから、データの種類ごとに置き場所・見られる人・控え・消す担当・使わなくなったサービスの残りを一覧にし、自己点検4項目の回答の根拠と不足を出すデモ。「記録なし」「未聞き取り」を「実施していない」に置き換えず、人が回答と対策の順番・担当・期限を決め、契約先の一部だけの回答と次の点検での変化を記録して書き出します。一覧にない場所のデータや、閲覧・漏えいの有無を確かめた結果ではありません。 |
| [ai-reply-disclosure-review](https://github.com/gishi-dev/ai-reply-disclosure-review) | 架空の卸売会社の問い合わせ9通への返信の下書きを、最初の形と直した形に通し、社外に出せない取引先の名前・卸値・添付がどこで止まり、どこをすり抜けるかを比べるデモ。人が本文を直して承認・差し戻し・営業担当への確認を理由付きで記録し、止める表記を足して照合し直して、判断の記録を書き出します。社外に出せない情報をすべて見つけられることを確かめた結果ではありません。 |
| [tax-document-request-desk](https://github.com/gishi-dev/tax-document-request-desk) | 架空の税理士事務所で、顧問先7件から届いた資料と返事を「届いた・届いていない・人が確かめる」に分け、もう一度お願いする資料だけを文にするデモ。人が原本を見て区分を直し、文を整えて「送ってよい」かを理由付きで記録します。後から資料が届くと確認に戻り、判断の記録を書き出します。メールの送信はせず、税務の質問には答えずに税理士へ回します。保存済みのAIの出力例を再生するため、APIキーは不要です。 |
| [ai-dev-workflow](https://github.com/gishi-dev/ai-dev-workflow) | Claude Code・Codex で開発を回す進め方と、AIに渡すルールファイルの見本。IssueからAIが実装し、自己レビューと人の承認を経てマージするまでの仕組みをまとめています。 |

| サポートAIチャット | 問い合わせメールの仕分け |
|---|---|
| ![サポートAIチャット](https://raw.githubusercontent.com/gishi-dev/support-faq-rag/main/images/chat-answer.png) | ![問い合わせメールの仕分け](https://raw.githubusercontent.com/gishi-dev/inquiry-triage/main/images/inbox.png) |

![調達ナビの比較画面](https://raw.githubusercontent.com/gishi-dev/procurement-navigator/main/images/comparison.png)

デモに登場する会社・製品・人物・メール・仕入先・取引条件は、すべて架空のものです。
