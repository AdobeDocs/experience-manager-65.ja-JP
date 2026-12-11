---
title: Adobe Experience Manager 6.5 リリースの累積的な主な機能および機能強化。
description: 以前の 8 つのサービスパックリリースから Adobe Experience Manager 6.5 に加えられた主な機能および機能強化の累積リストです。
content-type: reference
docset: aem65
feature: Release Information
role: User,Admin,Developer
exl-id: 01fe5b53-2244-445f-a4d0-bd58ea38b611
solution: Experience Manager
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 7b45d6cdf417d693fd0b9ae095129d115550166a
workflow-type: tm+mt
source-wordcount: '3308'
ht-degree: 77%
---
# 累積的な主な機能および機能強化

以前の 8 つのサービスパックリリースに対する Adobe Experience Manager 6.5 の主な機能および機能強化の累積リストです。

詳しくは、[Adobe Experience Manager 6.5 の最新のサービスパックリリースノート](/help/release-notes/release-notes.md)も参照してください。


## AEM 6.5 サービスパック 23 - 2025年5月22日（PT）

### Forms {#forms-sp23}

* [静的 PDF の混合テキストスタイルを用いたアクセシブルなハイパーリンク](https://helpx.adobe.com/content/dam/help/ja/experience-manager/6-5/forms/pdf/using-designer.pdf)：静的 PDF で混合テキストスタイルを含むハイパーリンクが、単一のアクセシブルな要素としてタグ付けされるようになりました。 この機能強化により、タグツリー構造が簡素化され、スクリーンリーダーのナビゲーションが改善され、アクセシビリティコンプライアンスが向上します。

* [更新されたサポート対象プラットフォームのマトリックス](/help/forms/using/aem-forms-jee-supported-platforms.md)

  最新バージョンでは、サポート対象プラットフォームマトリックスのアップデートを行い、新しいテクノロジーとの互換性を確保します。

  * IBM® Content Manager クライアント 8.7

  * MongoDB Enterprise 7.0

  * MySQL 8.4

  * Microsoft® SQL Server 2022

  * Microsoft® SQL Server JDBC ドライバー 12.8

  * Red Hat® Enterprise Linux® 9（Kernel 4.x、64 ビット版）

* [&#x200B; セキュアファイル添付コンポーネント &#x200B;](https://experienceleague.adobe.com/ja/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/file-attachment)：セキュリティ対策として、コンポーネントは、許可されたファイルタイプチェックをバイパスしようとする拡張機能が変更されたファイルの送信を防ぐようになりました。 有効なファイルタイプのみが受け入れられるように、このようなファイルは送信中にブロックされます。

## AEM 6.5 サービスパック 22 - 2024年11月21日（PT）

### Sites {#sites}

[ユニバーサルエディター](/help/sites-developing/universal-editor/introduction.md)が機能パックの適用により、AEM 6.5 でヘッドレスユースケースに使用できるようになりました。

### [!DNL Assets]

IPTC タブは、[!UICONTROL 代替テキスト]と[!UICONTROL 詳細な説明]テキストフィールドをサポートするようになりました。 （Assets-34918）

### Forms {#forms-sp22}

#### AEM Forms の新しい GA 機能 {#ga-aem-forms-sp22}

* [インタラクティブなコミュニケーションの Batch API](https://experienceleague.adobe.com/ja/docs/experience-manager-65/content/forms/interactive-communications/create-interactive-communication#output-format-print-channel) でフォント埋め込みを有効にするサポートの追加 - インタラクティブなコミュニケーションには、Batch API で生成された PDF に Adobe Ming および Adobe Myungjo フォントを埋め込むサポートが含まれるようになりました。 この機能強化により、フォントサブセットを使用している場合でも、生成されたドキュメントで正確なテキストレンダリングが確保され、PDF 出力での多言語コンテンツのサポートが向上します。

* [PDF アクセシビリティに対する Table of Content API](/help/forms/using/aem-document-services-programmatically.md#auto-tag-pdf-documents-auto-tag-api) - OSGi 上の AEM Forms では、アクセシビリティ標準の PDF を強化する新しい TOC Tag API をサポートするようになりました。 これにより、支援テクノロジーを使用するユーザーが PDF にアクセスしやすくなります。

* [&#x200B; フラグメント XDPの解決](/help/forms/using/assembler-service.md#resolve-references-on-crx-repository-resolve-references-on-crx-repository) - OSGi上のAEM Formsで、プライマリ XDPで参照され、Adobe CRX リポジトリに保存されているフラグメント XDPが解決されるようになりました。

* [PDF/A コンプライアンスの機能強化](/help/forms/developing/pdf-a-documents.md#converting-documents-to-pdfa-documents-converting-documents-to-pdf-a-documents) - ユーザーは、アクセシビリティを確保し、これらの標準に準拠していることを確認しながら、アーカイブ目的でPDFをPDF/A形式（1a、2a、3a）に変換できるようになりました。

* **静的なPDF ドキュメントのフォントの自動サイズ変更のサポート** - AEM Forms Designer、OutputService、およびFormsServiceでは、静的なPDFのフォントの自動サイズ変更がサポートされるようになりました。 ユーザーがテキスト、数値、パスワード、日時の各フィールドのフォントサイズを 0 に設定すると、フィールド全体のサイズは変更されずに、これらのフィールド内のフォントサイズが自動調整されます。 この機能を使用するには、ユーザーはカスタム XCI：`<behaviorOverride>patch-LC-3921991:1</behaviorOverride>` でフラグを渡します。

#### AEM Forms の新しいベータ版機能 {#beta-aem-forms-sp22}

ベータ版の機能は、新しいイノベーションにアクセスし、開発を支援する機会を提供します。 お使いの環境でベータ版機能を有効にすることに興味がありますか？ 興味のある機能のリストを添えて、公式アドレスから aem-forms-ea@adobe.com にメールを送信してください。

* [hCaptcha](/help/forms/using/integrate-adaptive-forms-hcaptcha.md)および[Cloudflare Turnstile CAPTCHA サービス &#x200B;](/help/forms/using/integrate-adaptive-forms-turnstile.md): AEM Formsでは、次のCaptcha サービスをサポートしています。
  * hCaptcha は、チェックボックスウィジェットを使用してユーザーに入力を要求し、ボット、スパム、自動化された不正使用からフォームを保護します。 これにより、ユーザーのみが続行し、オンライン取引のセキュリティが強化されます。
  * Cloudflare Turnstileは、自動ボット、悪意のある攻撃、スパム、および不要な自動トラフィックからフォームを保護することを目的としたセキュリティ対策を提供します。 フォームの送信を許可する前に、ユーザーが個人であることを確認するためのチェックボックスが表示されます。

* アダプティブフォームのバージョン管理：
  * [&#x200B; アダプティブフォームの複数のバージョンを作成](/help/forms/using/add-versioning-reviews-comments.md) – 既存のフォームのバリエーションをユーザーが簡単に管理できるようになりました。 このプロセスにより、合理化された単一のワークフロー内で、バージョン管理をシンプルに、フォーム最適化の比較を容易に行えるようになります。
  * [アダプティブフォームの比較](/help/forms/using/compare-forms-core-components.md)：ユーザーは 2 つのフォームを簡単に比較して、その違いを特定できるようになりました。 チームメンバーがリビジョンを比較し、変更を効率的に議論できるので、共同作業がスムーズになります。

## AEM 6.5 サービスパック 21 - 2024年6月6日（PT）

### [!DNL Assets]

#### 機能強化

IPTC タブは、[!UICONTROL 代替テキスト]と[!UICONTROL 詳細な説明]テキストフィールドをサポートするようになりました。 （Assets-34918）

#### アクセシビリティ

* アセットの処理ステータスが「失敗」または「メタデータ失敗」の場合、キャプションとオーディオトラックの UI が適切に機能するようになりました。 （Assets-37281）
* アセットメタデータを保存して編集しようとすると、言語名が表示されるようになりました。 （Assets-37281）

### [!DNL Forms]

* **OAuth 資格情報のサポート**：既存のサービスアカウント（JWT）資格情報に代わる、サーバー間認証用の新しく使いやすい資格情報。 （NPR-41994）
* [AEM Forms のルールエディターの機能強化](/help/forms/using/rule-editor-core-components.md)：
  * `When-then-else` 機能を使用したネストされた条件の実装のサポート。
  * パネルやフォーム（フィールドを含む）の検証またはリセット。
  * カスタム関数内で、let やアロー関数（ES10 サポート）などの最新の JavaScript 機能をサポートします。
* [PDF アクセシビリティ用のAutoTag API](/help/forms/using/aem-document-services-programmatically.md#doc-utility-services-doc-utility-services): OSGi上のAEM Formsで、新しいAutoTag APIがサポートされるようになりました。これにより、タグ（段落およびリスト）を追加して、PDF アクセシビリティ標準を強化できます。 これにより、支援テクノロジーを使用するユーザーが PDF にアクセスしやすくなります。
* **16 ビット PNG のサポート**：PDF Generator の ImageToPDF サービスで、16 ビットの色深度を持つ PNG の変換をサポートするようになりました。
* **XDP 内の個々のテキストブロックにアーティファクトを適用**：Forms Designer では、XDP ファイル内の個々のテキストブロックを設定できるようになりました。 この機能を使用すると、作成された PDF でアーティファクトとして扱われる要素を制御できます。 これらの要素（ヘッダーやフッターなど）は、支援テクノロジーでアクセスできるようになります。 主な機能には、テキストブロックをアーティファクトとしてマークする機能と、これらの設定を XDP メタデータに埋め込む機能があります。 Forms Output サービスは、PDF の生成時にこれらの設定を適用し、適切な PDF/UA タグ付けを行います。
* **AEM Forms Designer は `GB18030:2022` 標準で認定されています**：`GB18030:2022` 認定により、Forms Designer では、中国語の Unicode 文字セットをサポートし、すべての編集可能なフィールドとダイアログボックスに漢字を入力できるようになりました。
* PDF Generator サービスを使用した [JEE サーバーでの WebToPDF ルートのサポート](/help/forms/using/admin-help/configure-service-settings.md#generate-pdf-service-settings-generate-pdf-service-settings)により、HTML ファイルを JEE 上で PDF ドキュメントに変換する WebToPDF ルートをサポートするようになりました。 このサポートは、既存の Webkit および WebCapture（Windows のみ）のルートに追加されます。 WebToPDF ルートは既にOSGiで使用でき、JEEに拡張されています。 現在、JEE と OSGi の両方のプラットフォームで、PDF Generator サービスは、様々なオペレーティングシステム間で次のルートをサポートします。
  * **Windows**：Webkit、WebCapture、WebToPDF
  * **Linux®**：Webkit、WebToPDF


## AEM 6.5 サービスパック 20 - 2024年2月22日（PT）

### [!DNL Assets]

* Dynamic Media では、Apple iOS／iPadOS の可逆 HEIC 画像形式をサポートするようになりました。 Dynamic Media 画像サービングおよびレンダリング API の[fmt](https://experienceleague.adobe.com/ja/docs/dynamic-media-developer-resources/image-serving-api/image-serving-api/http-protocol-reference/command-reference/r-is-http-fmt)を参照してください。
* マルチサイトマネージャー（MSM）では、エクスペリエンスフラグメントをライブコピーに効率的に一括ロールアウトするために、フォルダーやサブフォルダーを含むエクスペリエンスフラグメント構造をサポートするようになりました。

### [!DNL Forms]

* **AEM Forms on JEE におけるトランザクションレポート**：AEM Forms on JEE にトランザクションレポート機能が導入されました。 コンバージョン、レンディション、送信など、ドキュメントトランザクションの包括的な記録が可能になります。 この機能強化により、効率が向上し、より適切な記録管理が簡単になります。 システムはデフォルトで機能を無効にします。 管理 UI から有効にできます。
* **ECDSA サポートによるセキュリティの強化**：AEM Forms では、JEE スタックと OSGi スタックの両方で楕円曲線デジタル署名アルゴリズム（ECDSA）の堅牢なサポートを提供するようになりました。 ユーザーは、セキュリティを強化して PDF ドキュメントの署名、認証および検証を行うことができるようになりました。 サポートされる EC 曲線アルゴリズムには、次が含まれます。
  * SHA256 ダイジェストアルゴリズムを使用した ECDSA 楕円曲線 P256
  * SHA384 ダイジェストアルゴリズムを使用した ECDSA 楕円曲線 P384
  * SHA512 ダイジェストアルゴリズムを使用した ECDSA 楕円曲線 P512
* **Forms Designer 用の Windows 11 とのシームレスな互換性**：AEM Forms Designer で Windows 11 をサポートするようになり、スムーズなインストールと操作が保証されます。 ユーザーは、Forms Designerを再インストールしたり、互換性の問題に対処したりすることなく、Windows 11にアップグレードでき、中断のないワークフローを実現できます。
* **AEM Forms Designer のカスタム「キャプション」の役割によるアクセシビリティの強化**：AEM Forms Designer には「キャプション」と呼ばれるカスタムアクセシビリティの役割が含まれており、ユーザーはパーソナライズされたキャプション要素を含む XDP を作成できます。 この機能は、ユーザーがカスタムキャプションをドキュメントデザインに統合させることでアクセシビリティを強化し、包括性とユーザーエクスペリエンスを向上できます。

## AEM 6.5 サービスパック 19 - 2023年12月7日（PT）

* Sites ページエディター／画像コンポーネントユーザーがリモート Assets Cloud Service からアセットを参照できるようにしました。 （Sites-13448、Sites-13433）
* AEM では、リスト表示でのプロジェクトのナビゲーションを迅速化するために、サーバーサイドの並べ替えをサポートするようになりました。 プロジェクトノードは、インターフェイスに表示される前に、ユーザーが選択した列に基づいて並べ替えられます。

### [!DNL Forms]

* **新しいアダプティブフォームコアコンポーネント**：垂直タブ、利用条件、チェックボックスが追加され、フォームのスケーラビリティが向上します。
  * **[チェックボックスコンポーネント](https://experienceleague.adobe.com/ja/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/checkbox)**：コアコンポーネントに基づくアダプティブフォームにチェックボックスコンポーネントを含めることができるようになりました。 これにより、ユーザーは特定のオプションを選択または選択解除する二者択一の選択を行うことができます。 通常、小さなボックスとして表示され、クリックまたはタップすると、オンとオフの 2 つの状態を切り替えることができます。 チェックボックスは、はい／いいえ、または真／偽の選択肢を提示するために使用される一般的なフォーム要素です。

  * **[利用条件コンポーネント](https://experienceleague.adobe.com/ja/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/terms-and-conditions)**：コアコンポーネントベースのアダプティブフォームに利用条件コンポーネントが含まれるようになりました。 フォーム作成者はこのセクションを追加して、サービス、製品、またはプラットフォームの利用規約、条件、法的契約をユーザーに表示します。 このコンポーネントは、フォームを送信することで同意するルール、規制、義務についてユーザーに通知するように設計されています。

    ![垂直タブ、利用条件およびチェックボックスコンポーネント](/help/forms/using/assets/forms-components.png)

  * **[垂直タブコンポーネント](https://experienceleague.adobe.com/ja/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/vertical-tabs)**：コアコンポーネントに基づくアダプティブフォームでは、フォームのコンテンツをタブの垂直リストに整理し、構造化されたナビゲートしやすいレイアウトを提供できるようになりました。 フォーム内の垂直タブを使用すると、ナビゲーションとコンテンツの整理が簡単になり、ユーザーエクスペリエンスが向上します。 これらは、フォームに複数のセクションや複雑な情報が含まれている場合に特に役立ちます。

* **[64 ビット版のAEM Forms Designer](/help/forms/using/installing-configuring-designer.md)**: 64 ビット版のAEM Forms Designerは、フォーム作成のパフォーマンス、拡張性、メモリ管理を強化します。 64 ビットアーキテクチャは、大規模で複雑なプロジェクトの処理をサポートし、効率的なデザインワークフローを実現します。 このリリースでは、AEM Forms Designerの最新機能を使用します。

* **[アダプティブフォームとMicrosoft®SharePoint List](/help/forms/using/configuring-submit-actions.md#submit-to-microsoft&reg;-sharepoint-list)**&#x200B;を連携：AEM Formsは、SharePointのリスト機能を使用して、フォームデータをSharePoint Listに直接送信するための、すぐに使用できる統合機能を提供します。 Microsoft® SharePoint リストをフォームデータモデルのデータソースとして設定し、「フォームデータモデルを使用して送信」送信アクションを使用して、アダプティブフォームを SharePoint リストに接続できます。

* **[アダプティブフォームフラグメントのレコードのドキュメントのプロパティを設定するためのサポート](/help/forms/using/generate-document-of-record-for-non-xfa-based-adaptive-forms.md)**：アダプティブフォームエディターで、アダプティブフォームフラグメントとそのフィールドをカスタマイズできるようになりました。

* **64 ビット XMLFM**：64 ビット反復の XMLFM により、パフォーマンス、スケーラビリティ、洗練されたメモリ管理が導入されます。 これは、サーバーサイドにデプロイされた最初の 64 ビットネイティブサービスです。 XMLFM 64 ビットは、32 ビット版と比較して大きなメモリリソースにアクセスすることで、より大きなレンダリングワークロードをサポートします。 このアップデートでは、パフォーマンスが向上し、AEM Forms Server内のネイティブサービスフレームワークに主要な機能強化が導入されます。 このアップデートにより、AEM Forms サーバーでは 64 ビットのネイティブサービスをシームレスにサポートできます。

## AEM 6.5 サービスパック 18 - 2023年8月24日（PT）

* Assets、Dynamic Media - [Dynamic Media のビデオでの複数のキャプションとオーディオトラックのサポート](/help/assets/video.md#about-msma) - プライマリビデオに対し、複数の字幕と複数のオーディオトラックを簡単に追加できるようになりました。 この機能により、グローバルなオーディエンスがビデオにアクセスできるようになります。 1 つの公開済みプライマリビデオを複数の言語でグローバルオーディエンスに向けてカスタマイズし、様々な地理的地域のアクセシビリティガイドラインに従うことができます。 また、作成者は、ユーザーインターフェイスの 1 つのタブからサブタイトルとオーディオトラックを管理することもできます。
* Assets - 検索結果から、アセットが含まれるフォルダーの場所に移動でき、様々なアセット管理タスクを実行できるようになります。
* コンテンツフラグメントの Sites Polaris ピッカーのパフォーマンスが向上しました。
* Sites ページエディター／画像コンポーネントユーザーがリモート Assets Cloud Service からアセットを参照できるようにしました。
* システム内に多数のプロジェクトがあるリスト表示でプロジェクトをすばやく見つけるために、Adobeでサーバーサイドの並べ替えがサポートされるようになりました。 バックエンドでは、ユーザーインターフェイスでレンダリングする前に、ユーザーが選択した列でプロジェクトノードを並べ替えます。
* AEM 6.5.18.0 は、MongoDB 5.0～6.0 をサポートします。

### [!DNL Forms]

* **[ルールエディターでのカスタムエラーハンドラーによるエラー処理の強化](https://experienceleague.adobe.com/ja/docs/experience-manager-65/content/forms/adaptive-forms-advanced-authoring/standard-validation-error-messages-adaptive-forms)** - 外部サービスから返されたエラーに応じて（クライアントライブラリを使用して）カスタム関数を呼び出すことができるようになりました。 また、エンドユーザーに対してカスタマイズされた応答を提供できるようになりました。 または、サービスから返されたエラーに対して特定のアクションを実行できます。 例えば、特定のエラーコードに対してバックエンドでカスタムワークフローを呼び出したり、サービスが停止していることを顧客に通知したりできます

* **[Adobe Sign ワークフローステップの機能強化](https://experienceleague.adobe.com/ja/docs/experience-manager-65/content/forms/workflows/aem-forms-workflow-step-reference#sign-document-step)** - AEM ワークフローの Adobe Sign ワークフローステップは、次の機能強化で使用可能になります。

  * **Adobe Sign の行政 ID に基づいた認証によるセキュリティの機能強** - Adobe Acrobat Sign の行政 ID に基づいた認証は、追加の検証レイヤーを提供します。 これにより、ユーザーは行政発行の ID（運転免許証、国民 ID、パスポート）を使用して身元を認証できます。 この機能強化により、信頼できる ID ドキュメントを使用することで、署名プロセスの信頼性がさらに高まり、高度なセキュリティ、コンプライアンスおよびユーザー検証を必要とするシナリオに最適になります。

  * **Adobe Sign ドキュメントの監査記録による透明性の機能強化** - 監査記録機能を使用すると、Adobe Sign ドキュメントのライフサイクルに関する詳細なインサイトが得られます。 監査記録を使用すると、ドキュメントに関連するすべてのアクションとインタラクションの包括的な記録を保持できるようになります。 これらのアクションとインタラクションには、ドキュメントを表示、編集、署名したユーザーと、各イベントのタイムスタンプが含まれます。 この機能強化は、コンプライアンスの保持、紛争の解決、デジタル契約の整合性を確保する上で重要です。


  * **署名者を超える契約書の受信者の役割を拡張しました** - Adobe Acrobat Signでは、署名者を超える契約書の受信者の役割を拡張して、ワークフロー要件をより適切に一致させることができます。 有効にすると、契約の各受信者の役割を個別に設定でき、署名者がデフォルトになります。


* **[AEM Forms on JEE 完全インストーラー](https://experienceleague.adobe.com/ja/docs/experience-manager-65/content/forms/install-aem-forms/jee-installation/aem-forms-jee-supported-platforms)** - サービスパックには、AEM Forms on JEE 完全インストーラーが含まれており、以下を含む複数の新しいソフトウェアの組み合わせがサポートされます。
  * Microsoft® Windows Server 2022
  * Microsoft® Active Directory 2022
  * Oracle WebLogic 14C（Windows Server 2022）
  * Red Hat® JBoss® 7.4.10
  * MongoDB 6.0 <!-- it was previously MongoDB 4.4 -->
  * MySQL JDBC Connector 8

AEM 6.5 Forms on JEE 環境に最新ソフトウェアをインストールしている場合や、使用することを計画している場合は、AEM 6.5.18.0 Forms on JEE の完全なインストーラーを使用することをお勧めします。 新しく追加されたソフトウェアと非推奨のソフトウェアの一覧については、AEM Forms on JEEまたはOSGiのドキュメントを参照してください。

## AEM 6.5 サービスパック 17 - 2023年5月25日（PT）

* **検索エクスペリエンスの強化** - 検索結果に表示されるアセットに対して、次の操作を素早く実行できるようになりました。
  * ワークフローの作成
  * バージョンを作成
  * アセットの関連付けまたは関連付けを解除

  これらの操作を実行する場合、アセットの場所に移動してアセットのプロパティを表示する必要はありません。

* **Dynamic Media _スナップショット_**&#x200B;を使用すると、テスト画像またはDynamic Media URLを使用して、画像修飾子やスマートイメージングの最適化（WebPまたはAVIF出力、圧縮、スケーリングなど）をプレビューできます。 その後、各設定が画質とファイルサイズにどのように影響するかを即座に比較できます。
詳しくは、[Dynamic Media スナップショット](https://experienceleague.adobe.com/ja/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-snapshot)を参照してください。
* **Dynamic Media での DASH ストリーミング** - CMAF が有効な Dynamic Media ビデオ配信で、アダプティブストリーミング用の新しいプロトコル（DASH - HTTP での動的アダプティブストリーミング）が開始されました。 すべての地域で利用可能です。
* **Experience Manager SitesとコンテンツフラグメントをAssets Next-Generation Dynamic Mediaと統合** - ユーザーは、Experience Manager Sites 6.5でクラウドホスティングされたアセットを使用できるようになりました。 オンプレミスまたはManaged Servicesインスタンスでアセットをオーサリングし、配信することができます。

### [!DNL Forms]

* **[AEM ページエディター内のアダプティブフォーム](/help/forms/using/create-or-add-an-adaptive-form-to-aem-sites-page.md)**：AEM ページエディターを使用して、複数のフォームをすばやく作成し、Sites ページに追加できるようになりました。 この機能により、コンテンツ制作者は、動的な動作、検証、データ統合、ドキュメント生成、ビジネスプロセスの自動化など、アダプティブフォームコンポーネントを使用して、Sites ページ内でシームレスなデータキャプチャエクスペリエンスを作成できます。 以下の操作を実行できます。
  * フォームコンポーネントを AEM サイトエディターまたはエクスペリエンスフラグメントのアダプティブフォームコンテナコンポーネントにドラッグ＆ドロップして、アダプティブフォームを作成します。
  * AEM サイトエディター内でアダプティブフォームウィザードを使用すると、任意の Sites ページとは独立したフォームを作成して、自由に複数のページでそのフォームを再利用できます。
  * 複数のフォームを Sites ページに追加し、ユーザーエクスペリエンスを合理化し、柔軟性を高めます。
* **[Experience Manager Forms での reCAPTCHA Enterprise のサポート](/help/forms/using/captcha-adaptive-forms.md)** - Experience Manager Forms で reCAPTCHA Enterprise のサポートを追加しました。 この機能は、既存の Google reCAPTCHA v2 のサポートに加えて、不正なアクティビティやスパムに対する保護を強化します。
* **[Adobe Acrobat Sign for Government with Experience Manager Formsのサポートを追加](/help/forms/using/adobe-sign-integration-adaptive-forms.md)** - AEM Formsは、Adobe Acrobat Sign for Government （FedRAMP準拠）と統合されるようになりました。 この統合により、政府関連アカウント（政府部門および政府機関）向けのアダプティブフォーム送信を使用して、電子サインの高度なコンプライアンスとセキュリティを実現します。 Adobe Acrobat Sign for Governmentとの統合により、Adobeのパートナーや官公庁のお客様は、Adaptive Formsで電子サインを使用して、最も重要で機密性の高い事業部門に対応することができます。 こうしたセキュリティの強化により、あらゆる電子サインがFedRAMP Moderate認定に準拠するようになり、Adobeの官公庁のお客様の信頼を高めることができます。
* **データ交換用に Experience Manager Forms と Salesforce の統合が有効化**：OAuth 2.0 クライアント資格情報フローを使用して、Experience Manager Forms と Salesforce アプリケーションの統合を設定します。 この機能により、アプリケーションの安全で直接の認証と承認が可能になり、ユーザーが関与しないシームレスな通信が可能になります。
* **ワークフローエンジンの最適化と機能強化**：ワークフローインスタンスの数を最小限に抑えて、ワークフローエンジンのパフォーマンスを向上させます。 `COMPLETED` および `RUNNING` ステータス値に加えて、ワークフローは 3 つの新しいステータス値、`ABORTED`、`SUSPENDED` および `FAILED` もサポートします。

## AEM 6.5 サービスパック 16 - 2023年2月23日（PT）

CMAF（[共通メディアアプリケーション形式]）が有効な Dynamic Media ビデオ配信で、アダプティブビットレートストリーミング用の新しいプロトコル DASH（HTTP での動的アダプティブストリーミング）が開始しました。

* アダプティブストリーミング（DASH/HLS）により、ビデオを視聴する際のエンドユーザーの操作性が向上します。
* DASH はアダプティブビデオストリーミングの国際標準プロトコルであり、業界で広く採用されています。
* 現在、アジア太平洋および北米で利用可能です。ヨーロッパ中東アフリカではまもなく提供予定です。

### [!DNL Forms]

* [ヘッドレスアダプティブフォーム](https://experienceleague.adobe.com/ja/docs/experience-manager-headless-adaptive-forms/using/overview)を使用すると、デベロッパーは、従来のグラフィカルユーザーインターフェイスではなく、API を介してアクセスおよび操作できるインタラクティブなフォームを作成、公開、管理できます。

* [アダプティブフォームコアコンポーネント](https://experienceleague.adobe.com/ja/docs/experience-manager-core-components/using/adaptive-forms/introduction#features)は、Adobe Experience Manager WCM コアコンポーネントの基盤上に構築された、BEM に準拠した 24 個のオープンソースからなるコンポーネント群です。 これらのコンポーネントはオープンソースなので、開発者は組織の特定のニーズに合わせて簡単にカスタマイズおよび拡張できます。 [WCM コアコンポーネント](https://experienceleague.adobe.com/ja/docs/experience-manager-core-components/using/get-started/authoring)をカスタマイズできる既存のスキルがあれば、これらのコンポーネントを簡単にカスタマイズおよびスタイル設定できます。

* OSGi上のAcrobat Reader拡張機能サービスでは、PDFでのデータの読み込みと書き出しの使用権限を有効にして、Adobe Acrobat Readerでデータを読み込みまたは書き出すための個別のオプションが提供されるようになりました。
