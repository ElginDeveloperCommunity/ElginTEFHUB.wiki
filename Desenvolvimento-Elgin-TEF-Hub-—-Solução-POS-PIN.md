<html>
<body>
<!--StartFragment--><h1><span>🖥️ Desenvolvimento Elgin TEF Hub — Solução POS PIN</span></h1><h2><span>📌 1. Visão geral da solução POS PIN</span></h2><p><span>O </span><strong><span>POS PIN Elgin</span></strong><span> é uma solução de integração que conecta uma </span><strong><span>Smart POS (maquininha inteligente de cartão)</span></strong><span> ao sistema de PDV (Ponto de Venda) por meio do </span><strong><span>Elgin TEF Hub</span></strong><span>.</span></p><p><span>Nessa modalidade, a Smart POS assume o papel do dispositivo responsável por processar as transações de pagamento, enquanto o sistema de PDV gerencia a venda e envia automaticamente os dados da transação para a maquininha.</span></p><p><span>Dessa forma, o operador não precisa informar manualmente o valor da venda na Smart POS, tornando o processo de pagamento mais rápido, seguro e integrado.</span></p><h3><span>🔄 Como funciona a integração?</span></h3><ol start="1"><li><p><span>O operador realiza a venda no sistema de PDV.</span></p></li><li><p><span>O PDV envia os dados da transação ao Elgin TEF Hub.</span></p></li><li><p><span>O Elgin TEF Hub estabelece a comunicação com a aplicação Smart TEF instalada na Smart POS.</span></p></li><li><p><span>A Smart POS recebe o valor da venda e inicia o processo de pagamento.</span></p></li><li><p><span>Após a conclusão da transação, o resultado é retornado ao sistema de PDV.</span></p></li></ol><h3><span>💡 Importante: compatibilidade com integrações existentes</span></h3><p><span>Se o sistema de PDV já possui integração homologada com o </span><strong><span>Elgin TEF Hub</span></strong><span>, não é necessário realizar um novo desenvolvimento ou uma nova homologação para utilizar a solução POS PIN.</span></p><p><span>O funcionamento permanece equivalente ao PINPAD tradicional: basta desconectar o PINPAD e utilizar a Smart POS em seu lugar.</span></p><p><span>Todo o material de desenvolvimento permanece o mesmo, independentemente da modalidade de integração utilizada:</span></p><ul><li><p><span>Integração via DLL;</span></p></li><li><p><span>Integração via Troca de Arquivos;</span></p></li><li><p><span>Integração via TEF Web.</span></p></li></ul><p><strong><span>Pré-requisito:</span></strong><span> ter uma Smart POS de produção de um modelo homologado.</span></p><div><hr></div><h2><span>📱 2. Verifique os modelos de Smart POS homologados</span></h2><p><span>Antes de iniciar a implantação, é necessário verificar se o modelo da Smart POS utilizado pelo cliente está homologado para trabalhar com o Elgin TEF Hub.</span></p><p><span>Consulte a relação de adquirentes e dispositivos homologados:</span></p><p><span>&lt;img width="350" height="550" alt="Smart POS homologadas" src="</span><a href="https://github.com/user-attachments/assets/dde09fc0-71d7-4f99-9a0c-861bc92dc786"><span>https://github.com/user-attachments/assets/dde09fc0-71d7-4f99-9a0c-861bc92dc786</span></a><span>" /&gt;</span></p><blockquote><p><span>[!IMPORTANT]</span><br><strong><span>Liberação prévia da aplicação Smart TEF</span></strong></p><p><span>Para as adquirentes </span><strong><span>PagSeguro, Stone e PicPay</span></strong><span>, é necessário solicitar previamente a liberação da aplicação Smart TEF junto à adquirência.</span></p><p><span>A Elgin realiza esse processo. Para isso, é fundamental preencher corretamente as informações solicitadas durante a abertura do pedido do cliente.</span></p></blockquote><h3><span>2.1. Informações necessárias para liberação</span></h3>
Adquirente | Informação necessária | Onde localizar | Prazo de liberação
-- | -- | -- | --
PagSeguro | NS (Número de Série) | Atrás da bandeja de impressão do terminal. | Até 24 horas
Stone | StoneCode | Menu Ajustes > Sobre. | Até 24 horas
PicPay | NS (Número de Série) | Atrás da bandeja de impressão do terminal. | Até 48 horas

<blockquote><p><span>[!NOTE]</span><br><span>A identificação do aplicativo pode variar conforme a adquirente. Para a Rede, utilize o nome </span><strong><span>Smart TEF MOBI</span></strong><span>.</span></p></blockquote><h2><span>✅ 6. Checklist de validação</span></h2><p><span>Antes de iniciar a utilização da solução POS PIN, confira os seguintes itens:</span></p><ul><li><span><input type="checkbox" disabled=""></span><div><p><span>O modelo da Smart POS está homologado.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>A liberação prévia foi realizada, quando necessária.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>O terminal está conectado à internet.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>O aplicativo Smart TEF está instalado e disponível.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>O terminal está atualizado.</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>O sistema de PDV já possui integração homologada com o Elgin TEF Hub.</span></p></div></li></ul><p><span>Após essas verificações, o ambiente estará preparado para iniciar os testes de integração e utilização da solução POS PIN.</span></p><div><hr></div><p><strong><span>Elgin TEF Hub | Documentação Técnica</span></strong></p><p><em><span>Integração de pagamentos com Smart POS.</span></em></p><!--EndFragment-->
</body>
</html># 🖥️ Desenvolvimento Elgin TEF Hub — Solução POS PIN

## 📌 1. Visão geral da solução POS PIN

O **POS PIN Elgin** é uma solução de integração que conecta uma **Smart POS (maquininha inteligente de cartão)** ao sistema de PDV (Ponto de Venda) por meio do **Elgin TEF Hub**.

Nessa modalidade, a Smart POS assume o papel do dispositivo responsável por processar as transações de pagamento, enquanto o sistema de PDV gerencia a venda e envia automaticamente os dados da transação para a maquininha.

Dessa forma, o operador não precisa informar manualmente o valor da venda na Smart POS, tornando o processo de pagamento mais rápido, seguro e integrado.

### 🔄 Como funciona a integração?

1. O operador realiza a venda no sistema de PDV.
2. O PDV envia os dados da transação ao Elgin TEF Hub.
3. O Elgin TEF Hub estabelece a comunicação com a aplicação Smart TEF instalada na Smart POS.
4. A Smart POS recebe o valor da venda e inicia o processo de pagamento.
5. Após a conclusão da transação, o resultado é retornado ao sistema de PDV.

### 💡 Importante: compatibilidade com integrações existentes

Se o sistema de PDV já possui integração homologada com o **Elgin TEF Hub**, não é necessário realizar um novo desenvolvimento ou uma nova homologação para utilizar a solução POS PIN.

O funcionamento permanece equivalente ao PINPAD tradicional: basta desconectar o PINPAD e utilizar a Smart POS em seu lugar.

Todo o material de desenvolvimento permanece o mesmo, independentemente da modalidade de integração utilizada:

- Integração via DLL;
- Integração via Troca de Arquivos;
- Integração via TEF Web.

**Pré-requisito:** ter uma Smart POS de produção de um modelo homologado.

---

## 📱 2. Verifique os modelos de Smart POS homologados

Antes de iniciar a implantação, é necessário verificar se o modelo da Smart POS utilizado pelo cliente está homologado para trabalhar com o Elgin TEF Hub.

Consulte a relação de adquirentes e dispositivos homologados:

<img width="350" height="550" alt="Smart POS homologadas" src="https://github.com/user-attachments/assets/dde09fc0-71d7-4f99-9a0c-861bc92dc786" />

> [!IMPORTANT]
> **Liberação prévia da aplicação Smart TEF**
>
> Para as adquirentes **PagSeguro, Stone e PicPay**, é necessário solicitar previamente a liberação da aplicação Smart TEF junto à adquirência.
>
> A Elgin realiza esse processo. Para isso, é fundamental preencher corretamente as informações solicitadas durante a abertura do pedido do cliente.

### 2.1. Informações necessárias para liberação

| Adquirente | Informação necessária | Onde localizar | Prazo de liberação |
|---|---|---|---|
| **PagSeguro** | NS (Número de Série) | Atrás da bandeja de impressão do terminal. | Até 24 horas |
| **Stone** | StoneCode | Menu `Ajustes > Sobre`. | Até 24 horas |
| **PicPay** | NS (Número de Série) | Atrás da bandeja de impressão do terminal. | Até 48 horas |

**Observação:** os prazos acima correspondem às informações de liberação disponibilizadas para cada adquirente.

---

## 📲 3. Instalação do aplicativo Smart TEF

A instalação do aplicativo **Smart TEF** varia conforme a adquirente e o modelo da Smart POS utilizado.

Existem duas modalidades de disponibilização:

- **Instalação mediante liberação prévia:** PagSeguro, Stone e PicPay.
- **Instalação diretamente pela loja de aplicativos:** demais adquirentes homologadas.

Após a abertura do pedido de liberação, será enviada uma notificação pelo campo **Mensagens do pedido** e também por e-mail quando a aplicação estiver liberada para instalação.

### 3.1. Acesso rápido aos procedimentos por adquirente

Utilize a tabela abaixo para acessar diretamente o procedimento correspondente à Smart POS do cliente.

| Adquirente | Loja / Aplicativo | Exige liberação prévia? | Procedimento |
|---|---|---|---|
| 🔵 **PagSeguro** | Loja de apps | Sim | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-pagseguro)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-pagseguro) |
| 🟢 **Stone** | Instalação automática | Sim | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-stone)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-stone) |
| 🟢 **PicPay** | Instalação automática | Sim | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-picpay)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-picpay) |
| 🔵 **Cielo** | Apps | Não | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-cielo)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-cielo) |
| 🟢 **Clover** | App Market | Não | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-clover)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-clover) |
| 🔴 **GetNet** | GetStore | Não | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-getnet)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-getnet) |
| 🔴 **Rede** | Laranjinha Store | Não | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-rede)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-rede) |
| 🟠 **SafraPay** | SafraPay Store | Não | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-safrapay)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-safrapay) |
| 🟣 **Vero** | Vero Store | Não | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-vero)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-vero) |
| 🟦 **SiPag** | App Market / Atualização nativa | Não | [[Acessar procedimento](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-sipag)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-sipag) |

---

## 🛠️ 4. Procedimentos detalhados de instalação por adquirente

### 🔵 4.1. PagSeguro

**Como instalar o aplicativo**

1. Na tela inicial da Smart POS, acesse o ícone **Loja de apps**.
2. No campo de pesquisa, digite `Smart TEF`.
3. Localize o aplicativo.
4. Clique em **Baixar/Instalar**.
5. Aguarde a conclusão da instalação.

**Possíveis problemas durante a instalação**

- Verifique se a aplicação já foi liberada no histórico do pedido. O prazo é de até **24 horas**.
- Após a liberação, reinicie a Smart POS conectada à internet e consulte novamente a loja de aplicativos.
- Certifique-se de que o terminal esteja conectado à internet, preferencialmente por Wi-Fi ou pelo chip 5G.
- Verifique se a bateria possui carga suficiente.
- Se o aplicativo continuar indisponível após o prazo de liberação, entre em contato com o Suporte de Produção Elgin.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🟢 4.2. Stone

**Como instalar o aplicativo**

Após a liberação da aplicação pela adquirência:

1. Certifique-se de que a Smart POS esteja conectada à internet.
2. Reinicie o terminal.
3. Aguarde a comunicação com a plataforma.
4. A aplicação Smart TEF será instalada automaticamente.

**Possíveis problemas durante a instalação**

- Verifique se a aplicação já foi liberada no histórico do pedido. O prazo é de até **24 horas**.
- Após a liberação, reinicie o terminal conectado à internet.
- Certifique-se de que a conexão com a internet esteja funcionando corretamente.
- Verifique se a bateria possui carga suficiente.
- Se a instalação automática não ocorrer, entre em contato com o Suporte de Produção Elgin.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🟢 4.3. PicPay

**Como instalar o aplicativo**

Após a liberação da aplicação pela adquirência:

1. Certifique-se de que a Smart POS esteja conectada à internet.
2. Reinicie o terminal.
3. Aguarde a comunicação com a plataforma.
4. A aplicação Smart TEF será instalada automaticamente.

**Possíveis problemas durante a instalação**

- Verifique se a aplicação já foi liberada no histórico do pedido. O prazo é de até **48 horas**.
- Após a liberação, reinicie a Smart POS conectada à internet.
- Certifique-se de que a conexão com a internet esteja funcionando corretamente.
- Verifique se a bateria possui carga suficiente.
- Se a instalação automática não ocorrer, entre em contato com o Suporte de Produção Elgin.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🔵 4.4. Cielo

**Como instalar o aplicativo**

1. Acesse a aba **Apps** na Smart POS.
2. Localize o aplicativo `Smart TEF`.
3. Clique em **Instalar**.
4. Informe o usuário e a senha cadastrados no site da Cielo.
5. Clique em **Confirmar**.
6. Após a conclusão, o aplicativo Smart TEF estará disponível para utilização.

**Possíveis problemas durante a instalação**

- Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com a Cielo.
- Durante a instalação, será solicitado o login e a senha cadastrados na Cielo. Em caso de problemas com essas credenciais, entre em contato diretamente com a adquirente.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🟢 4.5. Clover

**Como instalar o aplicativo**

1. Na tela inicial da Smart POS, abra o aplicativo **App Market**.
2. Pesquise por `Smart TEF`.
3. Localize o aplicativo.
4. Clique em **Instalar**.
5. Aguarde a conclusão do processo.

**Possíveis problemas durante a instalação**

- Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com o suporte da Clover.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🔴 4.6. GetNet

**Como instalar o aplicativo**

1. Na Smart POS, acesse a loja de aplicativos **GetStore**.
2. No campo de pesquisa, digite `SMARTTEF`.
3. Localize o aplicativo Smart TEF.
4. Clique em **Instalar**.
5. Aguarde a conclusão da instalação.

> [!IMPORTANT]
> **Atenção:** na pesquisa da GetStore, digite `SMARTTEF`, sem espaço entre as palavras.

**Possíveis problemas durante a instalação**

- Caso a Smart POS não possua a GetStore disponível, entre em contato com a GetNet.
- Em alguns casos, a GetStore poderá solicitar usuário e senha. Essas credenciais são fornecidas pela adquirente.
- Caso tenha dúvidas sobre o acesso à loja, entre em contato diretamente com a GetNet.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o aplicativo, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🔴 4.7. Rede

**Como instalar o aplicativo**

1. Na tela inicial da Smart POS, abra a loja **Laranjinha Store**.
2. Clique no ícone da **lupa**, localizado no canto superior direito.
3. No campo de pesquisa, digite `Smart TEF MOBI`.
4. Localize o aplicativo.
5. Clique em **Instalar**.
6. Aguarde a conclusão da instalação.

**Possíveis problemas durante a instalação**

- Caso a Smart POS não possua a Laranjinha Store disponível, entre em contato com a Rede.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF MOBI na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

> [!NOTE]
> Para os terminais da adquirente Rede, o aplicativo é identificado pelo nome **Smart TEF MOBI**.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🟠 4.8. SafraPay

**Como instalar o aplicativo**

1. Na tela inicial da Smart POS, clique nos **três pontinhos**, localizados no canto superior direito.
2. Digite a função `9998`.
3. Selecione o aplicativo **SafraPay Store**.
4. Na loja, pesquise por `SMARTTEF`.
5. Localize o aplicativo Smart TEF.
6. Clique em **INSTALAR**.
7. Aguarde a conclusão do processo.

**Possíveis problemas durante a instalação**

- Caso a Smart POS não possua a SafraPay Store disponível, entre em contato com a SafraPay.
- Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o SMARTTEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🟣 4.9. Vero

**Como instalar o aplicativo**

1. Na Smart POS, acesse a loja de aplicativos **Vero Store**.
2. Localize o aplicativo `Smart TEF`.
3. Clique em **INSTALAR**.
4. Aguarde a conclusão da instalação.

**Possíveis problemas durante a instalação**

- Caso a Smart POS não possua a Vero Store disponível, entre em contato com a Vero.
- Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

### 🟦 4.10. SiPag

O procedimento de instalação da SiPag varia conforme o modelo da Smart POS.

Identifique o modelo do terminal e siga as instruções correspondentes.

> [!IMPORTANT]
> **Atenção: modelos X990 e DX8000**
>
> Para os dispositivos **X990 e DX8000**, a SiPag não disponibiliza uma loja de aplicativos.
>
> Nesses modelos, o aplicativo Smart TEF é disponibilizado por meio de instalação nativa ou atualização do terminal, não sendo necessária a instalação manual pela loja.

#### 📱 Modelo P2

**Como instalar o aplicativo**

1. Na tela de aplicativos da Smart POS, abra o **App Market**.
2. Pesquise por `Smart TEF`.
3. Localize o aplicativo e clique em **Instalar**.
4. Após a conclusão, o Smart TEF estará disponível na tela de aplicativos.

**Onde localizar o aplicativo?**

Acesse a tela de aplicativos da maquininha e procure pelo ícone Smart TEF.

Caso o aplicativo não esteja visível, siga o procedimento de atualização ou instalação correspondente ao modelo do terminal.

**Possíveis problemas durante a instalação**

- Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com a SiPag.
- Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

#### 📱 Modelo X990

Nesse modelo, a atualização e disponibilização do aplicativo ocorrem automaticamente.

**Como atualizar o terminal**

1. Certifique-se de que o terminal esteja ligado e com carga suficiente.
2. Conecte a Smart POS à internet, preferencialmente por Wi-Fi, ou utilize a rede móvel do chip.
3. Reinicie o terminal.
4. Aguarde alguns minutos para que a Smart POS se comunique com a plataforma e inicie o download da atualização.
5. A atualização ocorre em segundo plano, sem exibição de uma tela específica de carregamento.
6. Após a atualização, o aplicativo **Smart TEF** deverá estar disponível na tela de aplicativos.

#### 📱 Modelo DX8000

**Como atualizar o terminal**

1. Pressione o botão de **liga/desliga**.
2. Aguarde a exibição do menu lateral direito.
3. Selecione **Services**.
4. Clique em **TEM Call**.
5. Selecione **Check for updates**.
6. Aguarde a conclusão do processo de atualização.
7. Ao finalizar, clique em **Close**.
8. O aplicativo **Smart TEF** deverá estar disponível na tela de aplicativos.

**Problemas durante a atualização — Modelos X990 e DX8000**

Caso ocorram falhas ou problemas durante a atualização do terminal, entre em contato diretamente com o suporte da adquirente SiPag.

[[⬆️ Voltar ao índice de adquirentes](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/Desenvolvimento-Elgin-TEF-Hub-%E2%80%94-Solu%C3%A7%C3%A3o-POS-PIN/_edit#31-acesso-r%C3%A1pido-aos-procedimentos-por-adquirente)](#31-acesso-rápido-aos-procedimentos-por-adquirente)

---

## 🔎 5. Localizando o aplicativo após a instalação

Após concluir a instalação ou atualização, acesse a tela inicial da Smart POS e localize o aplicativo correspondente.

| Adquirente | Nome do aplicativo |
|---|---|
| PagSeguro | Smart TEF |
| Stone | Smart TEF |
| PicPay | Smart TEF |
| Cielo | Smart TEF |
| Clover | Smart TEF |
| GetNet | Smart TEF |
| Rede | Smart TEF MOBI |
| SafraPay | Smart TEF |
| Vero | Smart TEF |
| SiPag | Smart TEF |

> [!NOTE]
> A identificação do aplicativo pode variar conforme a adquirente. Para a Rede, utilize o nome **Smart TEF MOBI**.

## ✅ 6. Checklist de validação

Antes de iniciar a utilização da solução POS PIN, confira os seguintes itens:

- [ ] O modelo da Smart POS está homologado.
- [ ] A liberação prévia foi realizada, quando necessária.
- [ ] O terminal está conectado à internet.
- [ ] O aplicativo Smart TEF está instalado e disponível.
- [ ] O terminal está atualizado.
- [ ] O sistema de PDV já possui integração homologada com o Elgin TEF Hub.

Após essas verificações, o ambiente estará preparado para iniciar os testes de integração e utilização da solução POS PIN.

---

**Elgin TEF Hub | Documentação Técnica**

*Integração de pagamentos com Smart POS.*