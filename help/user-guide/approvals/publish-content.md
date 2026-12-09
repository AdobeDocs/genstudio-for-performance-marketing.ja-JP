---
title: 承認済みコンテンツを公開
description: Adobe GenStudio for Performance Marketingを使用して、承認済みコンテンツを公開する方法を説明します。
feature: Content Review, Content Management
exl-id: 2bb93815-8a7f-40db-a56a-2aefda40a2f4
TQID: 'https://experienceleague.adobe.com/ATuTbgTanUA6iOrSNUCM2Kf3loY8UoAv1FTE-4HDmnM'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: dae8b49d-2853-4f33-a27d-a2bad09cbeb6
    internal-label: Content review
  - id: ec92a2bc-afe3-4ff0-a985-0c8ef22b4da0
    internal-label: Content management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '394'
ht-degree: 0%
---
# 承認済みコンテンツを公開

ブランドに即した承認済みコンテンツを作成する最終段階で、適切なメタデータを使用して[!DNL Content]に保存します。 （コンテンツエディターまたはクリエイター）は、承認されたアセットを[!DNL Content]に公開して最終決定できます。

プロジェクトベースのアクセス制御が有効になっている場合は、承認済みコンテンツを保存する前にドラフトのプロジェクトを確認します。 [ プロジェクトの操作](/help/user-guide/work-with-projects.md)を参照してください。

指定されたすべての承認者がドラフトを承認すると、ドラフトステータスは&#x200B;**Approved**&#x200B;に変更されます。 Adobe GenStudio for Performance Marketingは、エディターのキャンバスに&#x200B;_承認済みバリエーションを公開する準備ができました_ ポップアップを表示します。

その後、ドラフトを適切なメタデータを使用して[!DNL Content]に公開して、ドラフトを確定できます。 承認されたドラフトは、ドラフトを[!DNL Content]に公開するまで、他のGenStudio for Performance Marketing ユーザーには使用できません。

**承認済みコンテンツを公開するには**:

1. 承認済みドラフトに直接または&#x200B;_承認済みバリエーションからアクセスして、公開する準備ができました_ ポップアップを表示します。 このポップアップには、承認されたアセットの公開を延期する&#x200B;**[!UICONTROL 閉じる]** ボタンと、公開プロセスを開始する&#x200B;**[!UICONTROL 公開]** ボタンが含まれています。

1. 「**[!UICONTROL 公開]**」をクリックして、アセットまたはエクスペリエンスを[!DNL Content]に保存します。 GenStudio for Performance Marketingには、承認済みコンテンツ _ウィンドウの_&#x200B;確認の詳細が表示され、承認済みアセットのサムネールが表示されます。

1. GenStudio for Performance Marketingのプロンプトに従って、コンテンツに関する情報を追加します。 この情報はメタデータとして保存され、[!DNL Content]個のフィルターおよび検索操作に値が追加されます。 公開プロセスのこの時点で、アセットをGenStudio for Performance Marketing キャンペーンに追加できます。

1. コンテンツ公開プロセスが完了すると、GenStudio for Performance Marketingに&#x200B;_承認済みバリエーションが公開されました_ ポップアップが表示されます。 このポップアップウィンドウでは、次の操作を実行できます。

   * 「**[!UICONTROL コンテンツで開く]**」をクリックして、公開されたアセットまたはエクスペリエンスを表示します。

   * 「**[!UICONTROL 新しいものを作成]**」をクリックして、新しいコンテンツを作成します。

## 公開後

プロジェクトベースのアクセス制御が有効になっている場合、組織内のすべてのユーザーにアクセス権を付与するわけではありません。[!DNL Content]への公開は許可されません。 対象オーディエンスのプロジェクトとアイテムへのアクセスを確認します。 _アセットの詳細_ パネルには、アセットのアップロードと承認の履歴が表示されます。 保存されたコンテンツは、次の属性によって識別されます。

* **[!UICONTROL 作成者]**: アセットまたはエクスペリエンスをアップロードしたGenStudio ユーザーを特定します。
* **[!UICONTROL 承認履歴]**：承認日時と承認者を特定します。

ドラフトのアセットまたはエクスペリエンスを[!DNL Content]に保存した後、ドラフト URLが無効になります。

Workfront Proofとの連携を有効にしている場合、アセットまたはエクスペリエンスの公開後にプルーフコメントとバージョンが保存されます。
