---
title: 有料メディアアカウントの接続
description: Adobe GenStudio for Performance Marketingで有料メディアアカウントを連携し、広告とメディアをアクティベートしてモニタリングします。
level: Intermediate
role: Admin, Developer
feature: Reporting and Insights, Delivery and Activation
exl-id: e699041e-b462-45b3-8c4c-4de0d52cf0e6
TQID: 'https://experienceleague.adobe.com/bRZULjpCSNLeF7gVMmP1Kzm2OiWhRZwQ-X-1Z-a7IpY'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: dd48f9df-f2e2-49fe-a918-332a8e240ffe
    internal-label: Channels
  - id: e61505eb-ae0c-4fa0-a6cc-9f95313d4431
    internal-label: Reporting and insights
  - id: ee346811-ac0a-4c8b-a4ad-0e52218e112c
    internal-label: Delivery and activation
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '333'
ht-degree: 0%
---
# 有料メディアアカウントへの接続

_有料メディアアカウント_&#x200B;とは、企業が有料広告キャンペーンを管理および実行するサードパーティの広告プラットフォーム上のアカウントを指します。 ソーシャルメディアプラットフォームやディスプレイネットワークなどの有料チャネルを通じて、製品、サービス、ブランドを宣伝するために使用されます。 有料メディアアカウントをGenStudio for Performance Marketingに接続すると、データ交換を効率化し、[&#x200B; インサイトでのキャンペーンのパフォーマンスを監視](/help/user-guide/insights/overview.md)して、[Activate](/help/user-guide/activation/overview.md)で新しい広告プレースメントを配信できます。

プロジェクトベースのアクセス制御が有効になっている場合は、[&#x200B; アクティブなプロジェクト &#x200B;](/help/user-guide/work-with-projects.md)と目的の接続アカウントを確認します。 接続されたアカウントは、1つ以上のプロジェクトに割り当てるか、[!DNL GenStudio for Performance Marketing]全体で利用できるようにすることができます。 これらの割り当ては、インサイトとアクティベーションの両方に適用されます。 [接続アカウントのプロジェクトへの割り当て](/help/user-guide/work-with-projects.md#assign-a-connected-account-to-projects)を参照してください。 必要な接続アカウントが利用できない場合は、管理者にアクセス権の確認を依頼してください。

## データ収集

まず、GenStudio for Performance Marketingは最新の6か月間の履歴データをインポートします。 これにより、トレンドの分析、パフォーマンスの評価、情報にもとづいた意思決定などに役立つインサイトを獲得できます。 アカウント内のデータ量によっては、完全なデータ取り込みプロセスに1日から5日かかる場合があります。

>[!BEGINSHADEBOX]

**データ収集と保持ポリシー**

GenStudio for Performance Marketingは、チャネルデータを13か月保持します。 この保持ポリシーには、最初の接続中に取り込まれた6か月間のデータが含まれ、包括的な履歴データ分析とレポートが保証されます。

>[!ENDSHADEBOX]


## 有料メディアアカウントに接続

1. 省略記号&#x200B;**[!UICONTROL をクリック…左下のナビゲーションに]**&#x200B;個を追加します。

1. 歯車アイコンが表示されたSelect **[!UICONTROL Settings]**。

1. _[!UICONTROL 設定]_&#x200B;で、_[!UICONTROL データコネクタ]_ セクションからコネクタタイプを選択し、**[!UICONTROL 接続]**&#x200B;をクリックします。

   必要に応じて、接続されたアカウントが既に存在する場合は、_接続されたアカウント_&#x200B;をクリックして、アカウント名、詳細、ステータスのリストを表示できます。

1. コネクタタイプをSelectします。 前提条件として選択したコネクタタイプの特定のガイダンスページを確認し、接続手順を完了します。

   - [Google Campaign Manager 360](google-cm360.md)
   - [LinkedIn](linkedin-ads.md)
   - [Meta 広告](meta-ads.md)
