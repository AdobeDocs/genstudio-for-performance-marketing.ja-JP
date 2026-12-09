---
title: チャネルガイドラインの概要
description: GenStudio for Performance Marketing にチャネルガイドラインを追加し、ブランド表示のすべての側面を含む包括的なブランドプロファイルを作成します。
level: Beginner
feature: Brand Personalization, Product Personalization, Persona Personalization, Variant Generation, Generative AI
exl-id: 577c627b-0895-4958-a883-3133b4a3efde
TQID: https://experienceleague.adobe.com/npLTUIEvD5cUA7K4-awzRpJzgV9k0SRxobnavNaqUEY
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: ad3738c7-91ac-48ed-a914-fd0b03f89396
    internal-label: Compliance
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: afc6e550-6640-4eb4-a143-75ec86d23a66
    internal-label: Product personalization
  - id: be495d08-ecd1-455f-951e-c22de504e667
    internal-label: Content generation
  - id: cec71013-cf14-4e28-b808-3d3060935bcb
    internal-label: Persona personalization
  - id: f54ee13b-9545-4d68-9842-a12026e60aaf
    internal-label: Variant generation
  - id: fee2c7a9-112e-463c-b451-44aaecaa6966
    internal-label: Brand personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '546'
ht-degree: 92%
---
# GenStudio for Performance Marketing ガイドライン

>[!VIDEO](https://video.tv.adobe.com/v/3502932?captions=jpn&learn=on)

GenStudio for Performance Marketing ガイドラインでは、システムへのアップロードまたは手動での追加が可能です。これにより、ユーザーはブランドアイデンティティの本質を取得したブランドガイドラインを確立できます。

プロジェクトベースのアクセス制御が有効になっている場合は、プロジェクト範囲のガイドラインを作成する前に、[&#x200B; プロジェクトを選択してください](/help/user-guide/work-with-projects.md)。 システムマネージャーは、アクセス可能なあらゆるプロジェクトでブランドガイドラインを作成し、公開できます。 ユーザーは、招待されたプロジェクト全体で公開されたブランドを確認できます。

次のガイドラインは、AI 生成コンテンツをブランドアイデンティティやアクセシビリティの仕様に合わせてカスタマイズし、効果的なコンテンツのパーソナライゼーションを実現するのに役立ちます。

* 業界のベストプラクティスと個々のプラットフォームの仕様に基づく、[!DNL Brands] 用の[デフォルトチャネルガイドライン](/help/user-guide/guidelines/brands.md#default-channel-guidelines)
* ユーザー定義のガイドライン（[!DNL Brands]、[!DNL Products]、[!DNL Personas] など）
* Meta や LinkedIn などのチャネル用のプラットフォームガイドライン
* [米国障害者法（ADA）アクセシビリティガイドライン](#compliance)

ガイドラインは、AI 生成コンテンツを一意のブランドアイデンティティに合わせてカスタマイズし、効果的なコンテンツのパーソナライゼーションを実現するのに役立ちます。

![GenStudio for Performance Marketing のガイドライン](/help/assets/guidelines.png){width="650" zoomable="yes"}

GenStudio for Performance Marketing を使用して魅力的なマーケティングコンテンツを作成するには、まず [[!DNL Brands]](/help/user-guide/guidelines/brands.md)、[[!DNL Products]](/help/user-guide/guidelines/products.md)、[[!DNL Personas]](/help/user-guide/guidelines/personas.md) を追加して、包括的なブランドプロファイルを作成することから始めます。

各タイプの追加方法について詳しくは、[ガイドラインの追加](/help/user-guide/guidelines/add-guidelines.md)を参照してください。

## 機能

GenStudio for Performance Marketing ガイドライン：

* ブランドアイデンティティの複雑さを定義する
* 生成 AI がコンテンツを作成する際に使用する情報のベースリポジトリ（ロゴやフォント、ピクセル間隔、メッセージガイドラインの微妙なニュアンスなど個別の要素を含む）を作成する
* 定義したブランドアイデンティティが、各コンテンツの制作に確実に反映されるようにする
* 生成または[検証されるコンテンツ](#content-checks)のそれぞれに対してチェックするブランドアイデンティティのフレームワークとして機能させる
* 生成されたバリアントに対して、ADA アクセシビリティとプラットフォームのガイドラインを実装する

ブランド、製品、ペルソナに関するデータを GenStudio for Performance Marketing に組み込むことで、AI 生成コンテンツの品質を向上させ、包括的でカスタマイズされたブランドアイデンティティを確保できます。

## ユースケース

チャネルガイドラインは、生成されるコンテンツがブランドの目的の表示に準拠していることを確保するために、主に 2 つのユースケースに対応しています。

* [[!DNL Create]](/help/user-guide/create/overview.md) または [Content](/help/user-guide/content/overview.md) での&#x200B;**コンテンツ生成**
* コンテンツ制作プロセスの一部として行われる、[**ブランドの検証**](#content-checks)

## コンテンツチェック

アドビの生成 AI 機能と共に、[!DNL Brands]、[!DNL Products]、[!DNL Personas] は、GenStudio for Performance Marketing のすべてのコンテンツをブランドアイデンティティに一致させる上で、重要な役割を果たします。

GenStudio for Performance Marketing では、ブランドの検証やコンテンツチェック（ADAアクセシビリティ標準やプラットフォーム標準を含む）を行って、生成されたコンテンツについて、改善が必要な領域をハイライト表示したチェックリストを提供します。

[ブランドの検証](/help/user-guide/guidelines/brand-validation.md)を参照してください。

### コンプライアンス

Adobe GenStudio for Performance Marketing では、外部プラットフォームのガイダンスや ADA アクセシビリティ標準およびユーザー定義のガイドラインを統合し、すべてのバリアントをまたいでブランドの検証やコンテンツチェックを行います。

これらの累積コンプライアンスチェックには、以下が含まれます。

* **ADA アクセシビリティ** - 様々な能力を持つユーザーに対応した、包括的なコンテンツやデジタルエクスペリエンスの開発を確保するには不可欠です。 これらにより、web アクセシビリティ機能との整合性が確保され、すべてのユーザーに公平なアクセス権が提供されます。 GenStudio for Performance Marketing は現在、ADA レベル AA コピー（テキスト）アクセシビリティ標準を参照しています。
* **プラットフォームコンプライアンス**：Meta や LinkedIn など、各プラットフォームの特定のガイドラインを遵守し、業界のベストプラクティスに従うために不可欠です。 これらはシステムに存在するデフォルトのガイドラインで、[[!DNL Brand]  ガイドライン](/help/user-guide/guidelines/brands.md#brands-guidelines)に事前入力されています。
