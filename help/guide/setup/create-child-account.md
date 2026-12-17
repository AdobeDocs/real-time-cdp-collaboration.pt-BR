---
title: Contas pai e filho
description: Crie uma conta de filho no Real-Time CDP Collaboration selecionando um pai durante a configuração.
badgeBeta: label="Beta" type="Informative"
hide: true
source-git-commit: a4472f168be02d0206a0ccf650eb5f550d17dfaf
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 1%
---

# Contas pai e filho {#parent-and-child-accounts}

Conecte uma nova conta a uma conta existente no Real-Time CDP Collaboration selecionando um responsável durante a configuração.

## Relacionamentos de conta {#account-relationship-concepts}

Ao criar uma conta secundária, o Collaboration a conecta automaticamente à conta principal selecionada. Pai e filho descrevem a relação entre as contas, não suas funções como anunciantes ou editores.

Em uma configuração de rede de mídia de varejo típica, a rede usa uma conta de editor como principal. As marcas usam contas de anunciante como crianças.

## Pré-requisitos {#prerequisites}

Confirme se sua organização tem acesso à criação de contas de crianças. Esse recurso está disponível somente para organizações selecionadas.

Verifique se é possível abrir o fluxo de trabalho de configuração da conta no Collaboration. Para obter orientação geral sobre acesso, consulte a [visão geral sobre controle de acesso](/help/guide/permissions/overview.md).

Identifique uma conta existente do Collaboration em sua organização para usar como principal. Você pode selecionar qualquer tipo de colaborador, sujeito às [limitações conhecidas](#known-limitations).

## Criar uma conta de criança {#create-a-child-account}

Abra o [fluxo de trabalho de configuração da conta](/help/guide/setup/onboard-account.md#set-up-account). Em **[!UICONTROL Detalhes]**, insira um **[!UICONTROL Nome da conta]** e selecione a **[!UICONTROL Função]** e o **[!UICONTROL Setor]**.

Em seguida, selecione a conta identificada de **[!UICONTROL Conta principal]**.

![A etapa Detalhes de Configurar conta mostra uma conta existente selecionada no campo Conta pai.](../../assets/setup/create-child-account/select-parent-account.png)

Não é necessário configurar chaves de correspondência. A etapa **[!UICONTROL Chaves de correspondência]** desaparece depois que você seleciona um pai. Ao criar a conta de criança, ela herda chaves de correspondência e casos de uso do pai.

Conclua os detalhes de conta restantes necessários e selecione **[!UICONTROL Concluir]**. Uma caixa de diálogo de confirmação confirma que a conta filho foi criada com êxito.

![A guia Minha conta exibe o novo perfil de conta filho e a notificação Conta criada com êxito.](../../assets/setup/create-child-account/child-account-created.png)

## Localizar a conexão pai {#find-the-account-connection}

Para encontrar a conexão com o pai, primeiro alterne para a conta filho.

Em seguida, abra **[!UICONTROL Conectar]** e selecione **[!UICONTROL Minhas conexões]**. Localize o pai pelo nome de conta selecionado durante a configuração.

![A guia Minhas conexões na conta filho mostra o cartão da conta pai com status Ativo e a ação Exibir conexão.](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

Select **[!UICONTROL Exibir conexão]** para abrir os detalhes da conexão. Para obter mais informações, consulte [Exibir uma conexão](/help/guide/connect/manage-connections.md#view-connection).

## Encontrar uma conta de criança {#view-and-filter-accounts}

Para localizar uma conta filho por nome, primeiro alterne para a conta pai.

Em seguida, abra **[!UICONTROL Conectar]** e selecione **[!UICONTROL Minhas conexões]**. Em **[!UICONTROL Conexões existentes]**, localize a conta filho.

![A seção Conexões existentes na conta pai mostra o cartão de conta filho com status Ativo e a ação Exibir conexão.](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

Select **[!UICONTROL Exibir conexão]** para abrir os detalhes da conexão.

## Limitações conhecidas {#known-limitations}

Os seguintes limites se aplicam quando você cria uma conta de criança ou gerencia seu relacionamento:

* Você não pode usar uma conta de criança como pai de outra conta de criança.
* Cada conta secundária só pode ter uma conta principal.
* Você não pode converter uma conta existente em uma conta filha atribuindo-a a uma conta pai.
* Não é possível remover o relacionamento primário de uma conta secundária.

## Próximas etapas {#next-steps}

Depois de criar uma conta de criança, você pode conceder acesso aos públicos-alvo da conta pai por meio de uma conexão qualificada. Se a concessão permitir a criação de público-alvo, você também poderá usar os públicos-alvo compartilhados para criar novos públicos-alvo na conta da criança. Se sua organização tiver acesso à ativação direta, você poderá configurá-la separadamente.

* [Conceder acesso aos públicos-alvo da conta principal](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [Encontrar e usar públicos-alvo compartilhados](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [Verificar pré-requisitos de ativação direta](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [Configurar e gerenciar destinos](/help/guide/destinations/manage-destinations.md)
