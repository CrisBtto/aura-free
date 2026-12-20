<p align="center"><img src="./aura.png" alt="Símbolo do AURA" width="82"></p>

<h1 align="center">AURA Free</h1>
<p align="center"><strong>Quanto ainda falta vender para pagar as despesas do mês?</strong></p>
<p align="center">Gestão para pequenos negócios · Windows 10 e 11 x64 · Beta 0.8.2</p>
<p align="center"><a href="https://github.com/CrisBtto/aura-free/releases"><strong>↓ Ver versões e baixar para Windows</strong></a> · <a href="#instalação">Como instalar</a> · <a href="https://github.com/CrisBtto/aura-free/issues">Relatar um problema</a></p>

O AURA reúne vendas, estoque e despesas em um painel local. Se ainda faltam R$ 3.000 para cobrir as despesas e cada peça vendida por R$ 50 deixa R$ 30 depois dos custos variáveis, a meta é vender **100 peças**. O simulador permite comparar essa meta com o estoque disponível.

![Painel do AURA com dados de demonstração](./painel.png)

*Exemplo com dados fictícios. A versão para download começa com a base vazia.*

## O que você pode acompanhar

| Área | O que fazer |
|---|---|
| Vendas | Registrar vendas, acompanhar o faturamento e simular metas por produto. |
| Estoque | Consultar saldo, margem e alertas de reposição. |
| Suprimentos e produção | Cadastrar fornecedores, controlar insumos e registrar movimentações. |
| Pessoas e despesas | Estimar custos da equipe, pró-labore e despesas gerais. |

## Instalação

1. Abra [Releases](https://github.com/CrisBtto/aura-free/releases) e procure a versão **0.8.2 beta**. Se a lista estiver vazia, a publicação ainda está em preparação.
2. Em **Assets**, baixe `AURA-Free-0.8.2-beta-x64.zip`. Os arquivos automáticos “Source code” contêm apenas a apresentação deste repositório.
3. Clique com o botão direito no ZIP e selecione **Extrair tudo**. Guarde a pasta AURA no local definitivo.
4. Abra **Criar atalho.cmd** se quiser um atalho na Área de Trabalho. Para iniciar diretamente, abra **Abrir AURA.cmd**.
5. Mantenha a janela preta minimizada enquanto usa o painel. Para encerrar, volte à janela e pressione **Ctrl + C**. Fechar a aba do navegador mantém o serviço ativo.

O Python já está incluído. O pacote é gratuito, está em fase de avaliação e não possui assinatura digital. Mantenha as proteções do Windows ativas. Se houver um bloqueio, interrompa a instalação e informe o problema.

## Primeiro teste

Cadastre um produto com custo de R$ 20, preço de R$ 50 e saldo de 10 unidades. Informe R$ 300 em despesas do mês e registre a venda de uma unidade com baixa de estoque. Sem outras despesas, custos ou taxas, o painel deve indicar **R$ 270 a cobrir** e **9 unidades em estoque**.

## Dados e privacidade

Use dados fictícios nesta beta. Os cadastros ficam no perfil local do Windows, em `%LOCALAPPDATA%\AURA Free Beta`. O aplicativo não possui controle individual de acesso nem criptografia própria do banco. Faça cópias externas com o programa fechado. As simulações gerenciais precisam de validação contábil.

Ao [relatar um problema](https://github.com/CrisBtto/aura-free/issues), informe a versão do Windows e os passos que levaram ao erro. Não publique bancos de dados, informações pessoais ou endereços privados de acesso.

---

Desenvolvido por [Cristiano Boaretto](https://github.com/CrisBtto) · Python, Flask, SQLite, HTML, CSS e JavaScript
