# Guia do Parceiro – Elgin TEF Hub

## 📑 Índice

- [1. O que é o Elgin TEF Hub?](#1-o-que-é-o-elgin-tef-hub)
- [2. Materiais e documentação](#2-materiais-e-documentação)
  - [2.1. Repositório principal](#21-repositório-principal)
  - [2.2. Exemplos de integração](#22-exemplos-de-integração)
  - [2.3. Instaladores](#23-instaladores)
  - [2.4. Documentações técnicas](#24-documentações-técnicas)
- [3. Instalação e ativação](#3-instalação-e-ativação)
  - [3.1. Manual de instalação](#31-manual-de-instalação)
  - [3.2. Dados para ativação](#32-dados-para-ativação)
- [4. PIX no Elgin TEF Hub](#4-pix-no-elgin-tef-hub)
  - [4.1. Leitura do pagamento PIX](#41-leitura-do-pagamento-pix)
  - [4.2. Validação do QR Code PIX em homologação](#42-validação-do-qr-code-pix-em-homologação)
- [5. POS PIN no Elgin TEF Hub](#5-pos-pin-no-elgin-tef-hub)
  - [5.1. Utilização do POS PIN](#51-utilização-do-pos-pin)
  - [5.2. Ativação da Smart POS em homologação](#52-ativação-da-smart-pos-em-homologação)
- [6. Processo de homologação](#6-processo-de-homologação)
- [7. Suporte durante a homologação](#7-suporte-durante-a-homologação)
- [8. Links úteis – Resumo](#8-links-úteis--resumo)
---

## 1. O que é o Elgin TEF Hub?

O Elgin TEF Hub é a solução de Transferência Eletrônica de Fundos (TEF) da Elgin, desenvolvida para permitir a integração entre sistemas de automação comercial (PDV) e soluções de pagamento.

A solução disponibiliza diferentes modalidades de integração, permitindo que o parceiro escolha a opção mais adequada à arquitetura e à tecnologia utilizada em seu sistema.

### Modalidades de integração disponíveis

- **TEF via DLL:** integração por meio de biblioteca disponibilizada pela Elgin, permitindo a comunicação direta entre o sistema do parceiro e o TEF Hub.
- **Troca de arquivos:** integração utilizando o Gerenciador Padrão Elgin, por meio da geração e leitura de arquivos de comunicação.
- **TEF Web:** integração por meio de comunicação via Web.
- **TEF Android:** integração destinada a aplicações desenvolvidas para o sistema operacional Android.

---

## 2. Materiais e documentação

A Elgin disponibiliza materiais técnicos, exemplos de implementação, instaladores e documentações para auxiliar o parceiro durante o processo de integração.

### 2.1. Repositório principal

Acesse o repositório oficial do Elgin TEF Hub:

[Elgin TEF Hub – Repositório GitHub](https://github.com/ElginDeveloperCommunity/ElginTEFHUB)

### 2.2. Exemplos de integração

Neste repositório estão disponíveis exemplos práticos para auxiliar o desenvolvedor na implementação das diferentes modalidades de integração.

[Acessar exemplos de integração](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/tree/master/Exemplos%20TEF )

Os exemplos disponíveis contemplam:

- Integração via TEF Web;
- Integração via Android;
- Integração via Gerenciador Padrão com troca de arquivos;
- Integração via DLL.

### 2.3. Instaladores

Os instaladores necessários para utilização do Elgin TEF Hub estão disponíveis no repositório abaixo:

[Acessar instaladores do Elgin TEF Hub](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/tree/master/ELGIN%20TEF%20HUB)

Estão disponíveis versões para:

- Windows;
- Linux;
- Android;
- POS PIN.

### 2.4. Documentações técnicas

Consulte a documentação correspondente à modalidade de integração escolhida:

| Modalidade | Documentação |
|---|---|
| DLL | [Documentação TEF via DLL](https://elgindevelopercommunity.github.io/group__t2.html) |
| Troca de arquivos | [Documentação via Troca de Arquivos](https://elgindevelopercommunity.github.io/group__t0.html) |
| TEF Web | [Documentação TEF Web](https://elgindevelopercommunity.github.io/group__g14.html) |
| TEF Android | [Documentação TEF Android](https://elgindevelopercommunity.github.io/group__idh1.html) |

---

## 3. Instalação e ativação

Após escolher a modalidade de integração e realizar o download do instalador correspondente, será necessário instalar e ativar o Elgin TEF Hub.

### 3.1. Manual de instalação

Para realizar a instalação e ativação, consulte o manual disponibilizado pela Elgin:

OBS: Selecionar a opção Homologação durante a instalação conforme imagem abaixo:

<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/af6d19fc-3150-4505-9c8e-274ea811baf4" />

[Manual de Instalação e Ativação – Windows](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BElgin-TEF-Hub%5D-Instala%C3%A7%C3%A3o-e-ativa%C3%A7%C3%A3o-no-Windows)

[Manual de Instalação e Ativação – Android](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Como-ativar-TEF-HUB-ANDROID-%E2%80%90-Homologa%C3%A7%C3%A3o)

[Manual de Instalação e Ativação – Linux](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Como-instalar-Elgin-TEF-HUB-%E2%80%90-LINUX)

### 3.2. Dados para ativação

Durante o processo de ativação, utilize os dados correspondentes ao sistema operacional:

#### Windows

- CNPJ: 85240446000146
- ID do Terminal: deixar em branco.

#### Windows - POS PIN (Smart POS)

- *CNPJ:* 50059011000115
- *ID do Terminal:* deverá ser solicitado ao Suporte Técnico – Homologação TEF e DFE.

*Importante ⚠️:* Primeiro, realize a ativação da Smart POS conforme as orientações descritas no tópico [5.2. Ativação da Smart POS em homologação](#52-ativação-da-smart-pos-em-homologação).

Após concluir a ativação da Smart POS, entre em contato com o suporte técnico homologação para solicitar a configuração e liberação do ID do Terminal.

#### Android

- CNPJ: 52556578000807
- ID do Terminal: solicitar ao suporte de Homologação Elgin a geração do terminal antes de prosseguir com os testes.

#### Linux

- CNPJ: 14200166000166
- ID do Terminal: deixar em branco.

**Atenção ⚠️ – Ativação Linux:**

Após realizar a ativação e executar uma venda de teste, poderá ser apresentado o erro 0240.
Nesse caso, o parceiro deverá acionar o suporte de Homologação Elgin e encaminhar o hostname do computador utilizado nos testes para que seja realizada a liberação necessária.

---
## 4. PIX no Elgin TEF Hub

O Elgin TEF Hub permite realizar operações de pagamento via PIX, possibilitando que o sistema de automação comercial integrado à solução execute transações utilizando essa modalidade de pagamento.

### 4.1. Leitura do pagamento PIX

Para implementar a leitura e o tratamento do pagamento PIX, o parceiro deverá consultar a documentação técnica e os exemplos disponibilizados pela Elgin, observando os procedimentos correspondentes à modalidade de integração utilizada.

Consulte os exemplos e a documentação:

- [Repositório de exemplos de integração Elgin TEF Hub](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/tree/master/Exemplos%20TEF)

### 4.2. Validação do QR Code PIX em homologação

Durante os testes de homologação, o parceiro poderá utilizar o ambiente abaixo para validar o QR Code PIX gerado pela solução.

Para testar o pagamento do pix em homologação, abra o link abaixo no seu celular e aponte para o qrcode. 

[*Acessar ambiente de validação do QR Code PIX – Shipay*](https://apptest-staging.shipay.com.br/)

*Importante:* Utilize o ambiente de homologação para realizar as validações e os testes necessários antes de concluir o processo de homologação.

## 5. POS PIN no Elgin TEF Hub

O *POS PIN* faz parte da solução Elgin TEF Hub e permite que o parceiro utilize uma Smart POS no lugar do pinpad convencional para realizar o processamento das vendas.

Nessa modalidade, a transação é processada diretamente pela Smart POS, e o retorno da operação é enviado ao sistema de automação comercial (PDV), mantendo a integração entre o PDV e o meio de pagamento.

> ⚠️ *ATENÇÃO – COMPATIBILIDADE POS PIN*
>
> A solução *POS PIN é compatível exclusivamente com o sistema operacional Windows*. Portanto, sua utilização está disponível somente para integrações executadas nesse ambiente.

### 5.1. Utilização do POS PIN

Para utilizar o POS PIN, *não é necessário realizar uma nova homologação*.

Durante o processo de homologação do Elgin TEF Hub, o parceiro poderá validar a integração utilizando tanto o pinpad convencional quanto a Smart POS, permitindo testar as duas modalidades de operação.

### 5.2. Ativação da Smart POS em homologação

Para realizar a ativação da Smart POS em ambiente de homologação, siga as orientações disponíveis no manual abaixo:

[*Manual de Ativação do POS PIN – Homologação*](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN)

## 6. Processo de homologação

Para utilizar o Elgin TEF Hub em conjunto com o sistema de automação comercial do parceiro, é necessário realizar o processo de homologação.

O objetivo é validar a integração, garantindo que as operações de pagamento sejam executadas corretamente e que o sistema esteja preparado para trabalhar com a solução.

**OBS:** Para o processo de homologação é necessário você ter um pinpad ou SmartPOS para realização dos testes necessários.
No ambiente de homologação não é disponibilizado venda digitada (sem PINPAD).
[clique aqui para ver os modelos de pinpad compativeis](https://docs.google.com/spreadsheets/d/e/2PACX-1vSwSBblaOyk5WydiGHspGU77Wacscm8JbNX79PshbuyN8zmYsbS-OZXjHM5DXy83cw6IAog7UmFJVLt/pubhtml#gid=1250024031)


### Etapas da homologação

**1. Instalação e ativação**

Realizar o download do instalador correspondente ao sistema operacional, efetuar a instalação e concluir a ativação utilizando os dados informados neste guia.

**2. Acesso à documentação e aos exemplos**

O desenvolvedor deverá consultar a documentação técnica e os exemplos disponibilizados pela Elgin, de acordo com a modalidade de integração escolhida.

**3. Desenvolvimento da integração**

Implementar a comunicação entre o sistema de automação comercial e o Elgin TEF Hub, seguindo a documentação técnica e os exemplos disponibilizados.

**4. Execução dos testes**

Realizar os testes necessários para validar as operações de pagamento, contemplando os fluxos aplicáveis à integração.

**5. Preenchimento do roteiro de homologação**

Preencher o formulário com as informações do parceiro, sistema utilizado, modalidade de integração e demais dados necessários.

[Acessar formulário – Roteiro de Homologação Elgin TEF Hub](https://forms.office.com/r/NkYti38dfc)

**7. Análise das informações**

Após o envio do formulário, a equipe responsável realizará a análise das informações e dará andamento ao processo de homologação.

**8. Validação e conclusão**

Após a execução da validação do roteiro, a equipe de homologação dará o retorno da conclusão da homologação.

---

## 6. Suporte durante a homologação

Caso o parceiro encontre dificuldades durante a instalação, ativação ou desenvolvimento da integração, deverá acionar a equipe de suporte de Homologação Elgin.

Para agilizar o atendimento, é importante encaminhar:

- Nome do parceiro;
- CNPJ do parceiro;
- Modalidade de integração utilizada;
- Sistema operacional;
- Descrição da dificuldade encontrada;
- Mensagem ou código de erro apresentado;
- Evidências, como prints e logs, quando disponíveis.

Importante: Em casos de erro 0240 na ativação Linux, encaminhar também o hostname do computador.

### Contato do suporte técnico homologação

- *Telefone/WhatsApp:* [ (11) 99851-9559](https://wa.me/5511998519559)
- *Opção:* 2 – Homologação TEF e DFE.

---

## 7. Links úteis – Resumo

| Material | Link |
|---|---|
| Repositório Elgin TEF Hub | [Acessar](https://github.com/ElginDeveloperCommunity/ElginTEFHUB) |
| Exemplos de integração | [Acessar](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/tree/master/Exemplos%20TEF)|
| Instaladores | [Acessar](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/tree/master/ELGIN%20TEF%20HUB) |
| Documentação DLL | [Acessar](https://elgindevelopercommunity.github.io/group__t2.html) |
| Documentação Troca de Arquivos | [Acessar](https://elgindevelopercommunity.github.io/group__t0.html) |
| Documentação TEF Web | [Acessar](https://elgindevelopercommunity.github.io/group__g14.html) |
| Documentação TEF Android | [Acessar](https://elgindevelopercommunity.github.io/group__idh1.html) |
| Manual de instalação Windows | [Acessar](https://elgindevelopercommunity.github.io/group__idh1.html) |
| Adquirencias e Bandeiras aceitas em produção | [Acessar](https://docs.google.com/spreadsheets/u/0/d/e/2PACX-1vSwSBblaOyk5WydiGHspGU77Wacscm8JbNX79PshbuyN8zmYsbS-OZXjHM5DXy83cw6IAog7UmFJVLt/pubhtml?pli=1#gid=321797834) |
| Roteiro de homologação | [Preencher formulário](https://forms.office.com/r/NkYti38dfc) |


---

Elgin – Integração e Homologação

Estamos à disposição para apoiar os parceiros durante o processo de integração e homologação do Elgin TEF Hub.