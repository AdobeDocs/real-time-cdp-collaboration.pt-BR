---
title: Configurar o acesso à função baseada em conta
description: Saiba como criar uma função para uma conta específica no Adobe Real-Time CDP Collaboration. Atribua usuários à função para que cada equipe possa acessar a conta correta.
hide: true
source-git-commit: c618aa226a03333f2480b3c403069b2e3c4b5c64
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 2%
---

# Configurar acesso de função baseada em conta

Use o acesso a funções com base em contas no Adobe Real-Time CDP Collaboration para restringir os usuários a contas específicas. Crie uma função personalizada, associe-a a uma ou mais contas do Collaboration e atribua usuários à função.

## Antes de começar

Você precisa da função de **[!UICONTROL Gerente do Collaboration]** para criar contas e gerenciar permissões. A função concede acesso a todas as contas existentes e futuras do Collaboration na organização. Esse acesso inclui os dados, públicos-alvo, conexões e fluxos de trabalho associados a essas contas.

## Criar uma função específica da conta

Crie uma conta da Collaboration separada quando uma equipe ou marca precisar gerenciar seu trabalho separadamente. Em seguida, crie uma função para a conta.

1. Crie uma conta do Collaboration para a equipe.
1. Abra o espaço de trabalho **[!UICONTROL Permissões]**.
1. Select **[!UICONTROL Criar Função]**.
1. Insira um nome de função.
1. Select **[!UICONTROL Collaboration]** na lista suspensa de produtos.
1. O Select é a conta da Collaboration que os usuários devem acessar.
1. Atribua as permissões de recurso do Collaboration de que a equipe precisa.
1. Salve a função.

## Atribuir usuários à função

Adicione as pessoas que precisam de acesso à conta.

1. Abra a nova função.
1. Select **[!UICONTROL Adicionar usuários]**.
1. Procure e selecione os usuários que deseja adicionar.
1. Selecione **[!UICONTROL Salvar]**.

A função personalizada concede acesso somente às contas do Collaboration associadas a essa função.

## Exemplo: Restringir o acesso por equipe

Uma liga esportiva gerencia três equipes em uma organização da Collaboration. Crie uma conta separada e uma função personalizada para cada equipe:

| Conta do Collaboration | Função personalizada |
| --- | --- |
| Equipe 1 | Usuários da Equipe 1 |
| Equipe 2 | Usuários da Equipe 2 |
| Equipe 3 | Usuários da Equipe 3 |

Atribua aos usuários a função para sua equipe. Por exemplo, a função Usuários da Equipe 1 concede acesso à conta da Equipe 1, não à Equipe 2 ou Equipe 3.
