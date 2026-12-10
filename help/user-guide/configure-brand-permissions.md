---
title: ブランド権限の設定
description: ユーザーが目的のプロジェクトでブランドを作成、編集、公開できるように、プロジェクト エディターへのアクセスとSystem Manager製品プロファイルを設定する方法について説明します。
level: Intermediate
feature: Brand Personalization, Generative AI
exl-id: fc33ecd3-4403-4045-87af-012a0377226c
TQID: 'https://experienceleague.adobe.com/13RaDoLWSm8KjpzgsMkxAUOULez15KTUj6xF3QSb3vE'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: fee2c7a9-112e-463c-b451-44aaecaa6966
    internal-label: Brand personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a0d4a8acdaa8d6af9530ef03e8121a92627ef831
workflow-type: tm+mt
source-wordcount: '776'
ht-degree: 3%
---
# [!DNL Brand]権限の割り当て

[!DNL GenStudio for Performance Marketing]のプロジェクト ベースのアクセス制御を使用すると、プロジェクトに1つ以上のブランドを含めることができます。 以下の両方の要件を満たすユーザーは、エディターとして招待されたプロジェクトでブランドを作成できます。 `Adobe GenStudio Brands`という名前の別のプロジェクトは必要ありません。

プロジェクトでブランドを作成、編集、公開するには、次の両方が必要です。

* **[!UICONTROL 編集者]** プロジェクト権限を持つプロジェクトへの招待。
* ユーザーグループのメンバーシップが&#x200B;**[!UICONTROL Adobe GenStudio system manager]**&#x200B;製品プロファイルを割り当てました。

製品プロファイルとプロジェクト権限は、目的によって異なります。 System Manager製品プロファイルを割り当てても、ユーザーまたはそのグループをエディターとして目的のプロジェクトに招待する代わりにはなりません。

>[!NOTE]
>
>このガイダンスは、プロジェクトベースのアクセス制御が有効になっている組織に適用されます。 組織が移行していない場合は、Adobe アカウントチームで該当する設定を確認します。

Adobe システム管理者は、[Adobe Admin Console](https://helpx.adobe.com/jp/enterprise/using/admin-console.html#Overview)でユーザーグループと製品プロファイルを管理します。 次の手順を使用して、グループを準備し、そのメンバーにブランドを管理するプロジェクトへのアクセス権を付与します。

## 手順1：ユーザーグループの作成

ブランドマネージャーには、既存のユーザーグループを使用するか、同じ製品プロファイルとプロジェクトへのアクセスを必要とする人向けにユーザーグループを作成します。

**ユーザーグループを作成するには**:

1. Admin Consoleにログインし、**[!UICONTROL Users]** > **[!UICONTROL User Groups]**&#x200B;に移動します。

1. **[!UICONTROL 新規ユーザーグループ]**&#x200B;をクリックします。 _新しいユーザーグループを作成_ ポップアップが開きます。

1. 新しいグループの目的を特定するために、**[!UICONTROL ユーザーグループ名]** フィールドに有益なユーザーグループ名を追加します。 例：`Brand managers`

1. 必要に応じて、グループとその目的の説明を追加します。

1. 「**[!UICONTROL 保存]**」をクリックします。 Admin Consoleは、新しく作成されたグループの名前が付いた&#x200B;_新しいグループ_ ポップアップを開きます。

_エンタープライズおよびTeams管理ガイド_&#x200B;の「[&#x200B; ユーザーグループの管理](https://helpx.adobe.com/jp/enterprise/using/user-groups.html)」を参照してください。

## 手順2：製品プロファイルのユーザーグループへの割り当て {#step-2-assign-a-genstudio-system-manager-profile-to-the-user-group}

**[!UICONTROL Adobe GenStudio system manager]**&#x200B;製品プロファイルをユーザーグループに割り当てます。 メンバーは、ブランドを作成、編集、公開する前に、目的のプロジェクトにエディターがアクセスできる必要があります。

**ユーザーグループにプロファイルを割り当てるには**:

1. ユーザーグループに移動し、「**[!UICONTROL 割り当て済み製品プロファイル]**」タブを選択します。

1. Select **[!UICONTROL プロファイルを割り当て]**。 **[!UICONTROL 製品とプロファイルを割り当て]** ポップアップが開きます。

1. Select **[!UICONTROL Adobe GenStudio]** （**[!UICONTROL Select製品]** リスト）。

1. 「**[!UICONTROL 適用]**」を選択します。 **[!UICONTROL Select製品プロファイル]** ポップアップが開きます。

1. Select **[!UICONTROL Adobe GenStudio system manager]**。

1. 「**[!UICONTROL 適用]**」を選択します。 **[!UICONTROL 製品とプロファイルを割り当て]** ポップアップに、選択した製品プロファイルが表示されます。

1. 「**[!UICONTROL 保存]**」をクリックします。

_エンタープライズおよびTeams管理ガイド_&#x200B;の「[製品プロファイルをユーザーグループに割り当てる](https://helpx.adobe.com/jp/enterprise/using/user-groups.html)」を参照してください。

## 手順3：ユーザーグループにユーザーを追加する

System Manager製品プロファイルを使用して、グループにブランドを管理するユーザーを追加します。 グループメンバーシップは製品プロファイルを提供します。プロジェクトアクセスは個別に設定されます。

**ユーザーグループにユーザーを追加するには**:

1. _Admin Console_&#x200B;から、**[!UICONTROL Users]** > **[!UICONTROL User Groups]**&#x200B;に移動します。

1. Select ユーザーグループの名前。 _このユーザーグループにユーザーを追加_ ポップアップが開きます。

1. ユーザー名または電子メールアドレスを使用して、新規または既存のユーザーを追加します。 既存のユーザーの名前またはメールアドレスを入力すると、このAdobe組織に属する既知のユーザーの名前に一致する名前がこのフィールドに自動的に入力されます。 ユーザーグループの管理について詳しくは、_エンタープライズおよびTeams管理ガイド_&#x200B;の[&#x200B; ユーザーグループの管理](https://helpx.adobe.com/jp/enterprise/using/user-groups.html)を参照してください。

グループにユーザーを追加しても、手順5のプロジェクト招待は置き換えられません。

## 手順4：プロジェクトの選択 {#step-4-create-a-brands-project}

ブランドを含むプロジェクトを選択します。 既存のプロジェクトを利用するか、必要に応じて、チームの作業用にプロジェクトを作成します。 特定のプロジェクト名は必要ありません。

_エンタープライズおよびチーム管理ガイド_&#x200B;の「[&#x200B; プロジェクトの管理](https://helpx.adobe.com/jp/enterprise/using/projects-in-business-storage.html)」を参照してください。

## 手順5：ユーザーグループをプロジェクトに招待する

System Manager製品プロファイルを持つグループを、メンバーがブランドを作成、編集、公開するプロジェクトに招待します。 また、個々のグループメンバーをエディターとしてプロジェクトに招待することもできます。

**ユーザーグループをプロジェクトに招待するには**:

1. 目的のプロジェクトの&#x200B;**[!UICONTROL ユーザーを招待]** ダイアログを開きます。

1. System Manager製品プロファイルでユーザーグループを追加します。

1. プロジェクト権限としてSelect **[!UICONTROL Editor]**。

1. Select **[!UICONTROL 編集者として招待]**。

目的のユーザーがグループに属し、エディターが正しいプロジェクトにアクセスできることを確認します。 その後、[!DNL GenStudio for Performance Marketing]でそのプロジェクトを選択して、ブランドを作成、編集、公開できます。

プロジェクトの選択については[&#x200B; プロジェクトの操作](work-with-projects.md)、ブランドガイダンスについては[&#x200B; ブランド &#x200B;](guidelines/brands.md)、製品の役割とプロジェクトへのアクセスの違いについては[&#x200B; ユーザーの役割と権限](user-roles.md#project-access)を参照してください。
