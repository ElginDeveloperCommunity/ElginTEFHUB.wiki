<html>
<body>
<!--StartFragment--><h1><h2><span>📌 O que é a solução POS PIN?</span></h2><p><span>O </span><strong><span>POS PIN Elgin</span></strong><span> é uma solução de integração que conecta uma </span><strong><span>Smart POS (maquininha inteligente de cartão)</span></strong><span> ao sistema de PDV (Ponto de Venda) por meio do </span><strong><span>Elgin TEF Hub</span></strong><span>.</span></p><p><span>Nessa modalidade, a Smart POS funciona como o dispositivo responsável por realizar as transações de pagamento, enquanto o sistema de PDV gerencia a venda e envia automaticamente o valor da transação para a maquininha.</span></p><p><span>Dessa forma, o operador não precisa digitar manualmente o valor da venda na Smart POS, tornando o processo de pagamento mais rápido, seguro e integrado.</span></p><h3><span>🔄 Como funciona a integração?</span></h3><ol start="1"><li><p><span>O operador realiza a venda no sistema de PDV.</span></p></li><li><p><span>O PDV envia os dados da transação ao Elgin TEF Hub.</span></p></li><li><p><span>O Elgin TEF Hub estabelece a comunicação com a aplicação Smart TEF instalada na Smart POS.</span></p></li><li><p><span>A Smart POS recebe o valor e inicia o processo de pagamento.</span></p></li><li><p><span>Após a conclusão da transação, o resultado é retornado ao sistema de PDV.</span></p></li></ol><div><hr></div>

Sabe qual é a melhor parte? O sistema que já é homologado com nosso ELGIN TEF HUB, não precisa fazer novo desenvolvimento e nem Rehomologar o sistema, pois o POS PIN vai funcionar igual o PINPAD. Você desconecta o Pinpad e o POS entra no lugar. 

Todo material de desenvolvimento é o mesmo para integração DLL, Troca de arquivos e TEF WEB. 
Você só precisa ter uma SMART POS de produção em mãos.

<h1><span>📱 1. Verifique os modelos de Smart POS homologados</span></h1><p><span>Antes de iniciar o desenvolvimento e a implantação da solução, é importante verificar se o modelo de Smart POS utilizado pelo cliente está homologado para trabalhar com o Elgin TEF Hub.</span></p><p><span>Consulte abaixo a relação de adquirentes e dispositivos homologados:</span></p><p><span>&lt;img width="350" height="550" alt="Smart POS homologadas" src="https://github.com/user-attachments/assets/dde09fc0-71d7-4f99-9a0c-861bc92dc786" /&gt;</span></p><blockquote><p><span>[!IMPORTANT]</span><br><strong><span>Atenção: liberação prévia da aplicação</span></strong></p><p><span>Para as adquirentes </span><strong><span>PagSeguro, Stone e PicPay</span></strong><span>, é necessário solicitar a liberação da aplicação Smart TEF junto à adquirência.</span></p><p><span>Não se preocupe! A Elgin realiza esse processo para você. Basta acionar nosso time de integração para realizar a liberação</span></p>
Adquirente | Informação necessária | Onde localizar | Prazo
-- | -- | -- | --
PagSeguro | NS (Número de Série) | Atrás da bandeja de impressão do terminal. | 24 horas
Stone | StoneCode | Menu > Ajustes > Sobre. | 24 horas
PicPay | NS (Número de Série) | Atrás da bandeja de impressão do terminal. | 48 horas

<div><hr></div><h1><span>📲 2. Instalação do aplicativo Smart TEF</span></h1><p><span>A instalação do aplicativo </span><strong><span>Smart TEF</span></strong><span> varia de acordo com a adquirente e o modelo da Smart POS utilizado.</span></p><p><span>Das adquirentes homologadas, somente </span><strong><span>PagSeguro, Stone e PicPay</span></strong><span> exigem uma liberação prévia junto à adquirência.</span></p><p><span>Para as demais adquirentes, o aplicativo está disponível diretamente na loja pública de aplicativos do terminal, não sendo necessária essa solicitação prévia.</span></p><p><span>Após a abertura do pedido, você receberá uma notificação no campo </span><strong><span>Mensagens do pedido</span></strong><span> e também por e-mail quando a aplicação estiver liberada para instalação.</span></p><h2><span>Escolha sua adquirente</span></h2><p><span>Clique na adquirente correspondente ao terminal do seu cliente para consultar o procedimento de instalação:</span></p><ul><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-pagseguro"><span>PagSeguro</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-stone"><span>Stone</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-picpay"><span>PicPay</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-cielo"><span>Cielo</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-clover"><span>Clover</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-getnet"><span>GetNet</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-rede"><span>Rede</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-safrapay"><span>SafraPay</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-vero"><span>Vero</span></a></p></li><li><p><a href="https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-sipag"><span>SiPag</span></a></p></li></ul><div><hr></div><h1><span>🔵 3. Procedimentos de instalação por adquirente</span></h1><h2><span>🔵 PagSeguro</span></h2><h3><span>Como instalar o aplicativo</span></h3><ol start="1"><li><p><span>Na tela inicial da Smart POS, clique no ícone </span><strong><span>Loja de apps</span></strong><span>.</span></p></li><li><p><span>No campo de pesquisa, digite </span><strong><span>Smart TEF</span></strong><span>.</span></p></li><li><p><span>Localize o aplicativo e clique em </span><strong><span>Baixar/Instalar</span></strong><span>.</span></p></li><li><p><span>Aguarde a conclusão da instalação.</span></p></li></ol><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Verifique se a aplicação já foi liberada no histórico do pedido. O prazo de liberação da PagSeguro é de até </span><strong><span>24 horas</span></strong><span>.</span></p></li><li><p><span>Após a liberação, reinicie a Smart POS conectada à internet e consulte novamente a loja de aplicativos.</span></p></li><li><p><span>Certifique-se de que o terminal esteja conectado à internet, preferencialmente por Wi-Fi, ou por meio do chip 5G.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Se o aplicativo continuar indisponível após o prazo de liberação, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🟢 Stone</span></h2><h3><span>Como instalar o aplicativo</span></h3><p><span>Após a liberação da aplicação pela adquirência:</span></p><ol start="1"><li><p><span>Certifique-se de que a Smart POS esteja conectada à internet.</span></p></li><li><p><span>Reinicie o terminal.</span></p></li><li><p><span>Aguarde a comunicação com a plataforma.</span></p></li><li><p><span>A aplicação Smart TEF será instalada automaticamente.</span></p></li></ol><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Verifique se a aplicação já foi liberada no histórico do pedido. O prazo de liberação da Stone é de até </span><strong><span>24 horas</span></strong><span>.</span></p></li><li><p><span>Após a liberação, reinicie o terminal conectado à internet.</span></p></li><li><p><span>Certifique-se de que a conexão com a internet esteja funcionando corretamente.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Se a instalação automática não ocorrer, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🟢 PicPay</span></h2><h3><span>Como instalar o aplicativo</span></h3><p><span>Após a liberação da aplicação pela adquirência:</span></p><ol start="1"><li><p><span>Certifique-se de que a Smart POS esteja conectada à internet.</span></p></li><li><p><span>Reinicie o terminal.</span></p></li><li><p><span>Aguarde a comunicação com a plataforma.</span></p></li><li><p><span>A aplicação Smart TEF será instalada automaticamente.</span></p></li></ol><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Verifique se a aplicação já foi liberada no histórico do pedido. O prazo de liberação do PicPay é de até </span><strong><span>48 horas</span></strong><span>.</span></p></li><li><p><span>Após a liberação, reinicie a Smart POS conectada à internet.</span></p></li><li><p><span>Certifique-se de que a conexão com a internet esteja funcionando corretamente.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Se a instalação automática não ocorrer, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🔵 Cielo</span></h2><h3><span>Como instalar o aplicativo</span></h3><ol start="1"><li><p><span>Acesse a aba </span><strong><span>Apps</span></strong><span> na Smart POS.</span></p></li><li><p><span>Localize o aplicativo </span><strong><span>Smart TEF</span></strong><span>.</span></p></li><li><p><span>Clique em </span><strong><span>Instalar</span></strong><span>.</span></p></li><li><p><span>Informe o usuário e a senha cadastrados no site da Cielo.</span></p></li><li><p><span>Clique em </span><strong><span>Confirmar</span></strong><span>.</span></p></li><li><p><span>Após a conclusão, o aplicativo Smart TEF estará disponível para utilização.</span></p></li></ol><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com a Cielo.</span></p></li><li><p><span>Durante a instalação, será solicitado o login e a senha cadastrados na Cielo. Em caso de problemas com essas credenciais, entre em contato diretamente com a adquirente.</span></p></li><li><p><span>Certifique-se de que o terminal esteja conectado à internet.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.</span></p></li><li><p><span>Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🟢 Clover</span></h2><h3><span>Como instalar o aplicativo</span></h3><ol start="1"><li><p><span>Na tela inicial da Smart POS, abra o aplicativo </span><strong><span>App Market</span></strong><span>.</span></p></li><li><p><span>Pesquise por </span><strong><span>Smart TEF</span></strong><span>.</span></p></li><li><p><span>Localize o aplicativo e clique em </span><strong><span>Instalar</span></strong><span>.</span></p></li><li><p><span>Aguarde a conclusão do processo.</span></p></li></ol><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com o suporte da Clover.</span></p></li><li><p><span>Certifique-se de que o terminal esteja conectado à internet.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.</span></p></li><li><p><span>Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🔴 GetNet</span></h2><h3><span>Como instalar o aplicativo</span></h3><ol start="1"><li><p><span>Na Smart POS, acesse a loja de aplicativos </span><strong><span>GetStore</span></strong><span>.</span></p></li><li><p><span>No campo de pesquisa, digite </span><strong><span>SMARTTEF</span></strong><span>.</span></p></li><li><p><span>Localize o aplicativo Smart TEF.</span></p></li><li><p><span>Clique em </span><strong><span>Instalar</span></strong><span>.</span></p></li><li><p><span>Aguarde a conclusão da instalação.</span></p></li></ol><blockquote><p><span>[!IMPORTANT]</span><br><strong><span>Atenção:</span></strong><span> na pesquisa da GetStore, digite o nome </span><strong><span>SMARTTEF</span></strong><span>, sem espaço entre as palavras.</span></p></blockquote><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Caso a Smart POS não possua a GetStore disponível, entre em contato com a GetNet.</span></p></li><li><p><span>Em alguns casos, a GetStore poderá solicitar usuário e senha. Essas credenciais são fornecidas pela adquirente.</span></p></li><li><p><span>Caso tenha dúvidas sobre o acesso à loja, entre em contato diretamente com a GetNet.</span></p></li><li><p><span>Certifique-se de que o terminal esteja conectado à internet.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Caso não encontre o aplicativo, confirme se o modelo da Smart POS está homologado.</span></p></li><li><p><span>Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🔴 Rede</span></h2><h3><span>Como instalar o aplicativo</span></h3><ol start="1"><li><p><span>Na tela inicial da Smart POS, abra a loja </span><strong><span>Laranjinha Store</span></strong><span>.</span></p></li><li><p><span>Clique no ícone da </span><strong><span>lupa</span></strong><span>, localizado no canto superior direito.</span></p></li><li><p><span>No campo de pesquisa, digite </span><strong><span>Smart TEF MOBI</span></strong><span>.</span></p></li><li><p><span>Localize o aplicativo e clique em </span><strong><span>Instalar</span></strong><span>.</span></p></li><li><p><span>Aguarde a conclusão da instalação.</span></p></li></ol><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Caso a Smart POS não possua a Laranjinha Store disponível, entre em contato com a Rede.</span></p></li><li><p><span>Certifique-se de que o terminal esteja conectado à internet.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Caso não encontre o Smart TEF MOBI na loja, confirme se o modelo da Smart POS está homologado.</span></p></li><li><p><span>Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🟠 SafraPay</span></h2><h3><span>Como instalar o aplicativo</span></h3><ol start="1"><li><p><span>Na tela inicial da Smart POS, clique nos </span><strong><span>três pontinhos</span></strong><span>, localizados no canto superior direito.</span></p></li><li><p><span>Digite a função </span><strong><span>9998</span></strong><span>.</span></p></li><li><p><span>Selecione o aplicativo </span><strong><span>SafraPay Store</span></strong><span>.</span></p></li><li><p><span>Na loja, pesquise por </span><strong><span>SMARTTEF</span></strong><span>.</span></p></li><li><p><span>Localize o aplicativo </span><strong><span>Smart TEF</span></strong><span>.</span></p></li><li><p><span>Clique em </span><strong><span>INSTALAR</span></strong><span>.</span></p></li><li><p><span>Aguarde a conclusão do processo.</span></p></li></ol><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Caso a Smart POS não possua a SafraPay Store disponível, entre em contato com a SafraPay.</span></p></li><li><p><span>Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.</span></p></li><li><p><span>Certifique-se de que o terminal esteja conectado à internet.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Caso não encontre o SMARTTEF na loja, confirme se o modelo da Smart POS está homologado.</span></p></li><li><p><span>Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🟣 Vero</span></h2><h3><span>Como instalar o aplicativo</span></h3><ol start="1"><li><p><span>Na Smart POS, acesse a loja de aplicativos </span><strong><span>Vero Store</span></strong><span>.</span></p></li><li><p><span>Localize o aplicativo </span><strong><span>Smart TEF</span></strong><span>.</span></p></li><li><p><span>Clique em </span><strong><span>INSTALAR</span></strong><span>.</span></p></li><li><p><span>Aguarde a conclusão da instalação.</span></p></li></ol><h3><span>Problemas durante a instalação</span></h3><ul><li><p><span>Caso a Smart POS não possua a Vero Store disponível, entre em contato com a Vero.</span></p></li><li><p><span>Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.</span></p></li><li><p><span>Certifique-se de que o terminal esteja conectado à internet.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.</span></p></li><li><p><span>Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><div><hr></div><h2><span>🟦 SiPag</span></h2><h3><span>Como instalar o aplicativo</span></h3><p><span>O procedimento de instalação da SiPag varia de acordo com o modelo da Smart POS.</span></p><p><strong><span>Identifique o modelo do terminal e siga as instruções correspondentes.</span></strong></p><blockquote><p><span>[!IMPORTANT]</span><br><strong><span>Atenção: modelos X990 e DX8000</span></strong></p><p><span>Para os dispositivos </span><strong><span>X990 e DX8000</span></strong><span>, a SiPag não disponibiliza uma loja de aplicativos.</span></p><p><span>Nesses modelos, o aplicativo Smart TEF é disponibilizado por meio de instalação nativa ou atualização do terminal, não sendo necessária a instalação manual pela loja.</span></p></blockquote><h3><span>📱 Modelo P2</span></h3><ol start="1"><li><p><span>Na tela de aplicativos da Smart POS, abra o </span><strong><span>App Market</span></strong><span>.</span></p></li><li><p><span>Pesquise por </span><strong><span>Smart TEF</span></strong><span>.</span></p></li><li><p><span>Localize o aplicativo e clique em </span><strong><span>Instalar</span></strong><span>.</span></p></li><li><p><span>Após a conclusão, o Smart TEF estará disponível na tela de aplicativos.</span></p></li></ol><p><strong><span>Onde localizar o aplicativo?</span></strong></p><p><span>Acesse a tela de aplicativos da maquininha e procure pelo ícone Smart TEF.</span></p><p><span>Caso o aplicativo não esteja visível, siga o procedimento de atualização ou instalação correspondente ao modelo do terminal.</span></p><h3><span>Problemas durante a instalação — Modelo P2</span></h3><ul><li><p><span>Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com a SiPag.</span></p></li><li><p><span>Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.</span></p></li><li><p><span>Certifique-se de que o terminal esteja conectado à internet.</span></p></li><li><p><span>Verifique se a bateria possui carga suficiente.</span></p></li><li><p><span>Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.</span></p></li><li><p><span>Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.</span></p></li></ul><h3><span>📱 Modelo X990</span></h3><p><span>Nesse modelo, a atualização e disponibilização do aplicativo ocorrem automaticamente.</span></p><ol start="1"><li><p><span>Certifique-se de que o terminal esteja ligado e com carga suficiente.</span></p></li><li><p><span>Conecte a Smart POS à internet, preferencialmente por Wi-Fi, ou utilize a rede móvel do chip.</span></p></li><li><p><span>Reinicie o terminal.</span></p></li><li><p><span>Aguarde alguns minutos para que a Smart POS se comunique com a plataforma e inicie o download da atualização.</span></p></li><li><p><span>A atualização ocorre em segundo plano, sem exibição de uma tela específica de carregamento.</span></p></li><li><p><span>Após a atualização, o aplicativo </span><strong><span>Smart TEF</span></strong><span> deverá estar disponível na tela de aplicativos.</span></p></li></ol><h3><span>📱 Modelo DX8000</span></h3><ol start="1"><li><p><span>Pressione o botão de </span><strong><span>liga/desliga</span></strong><span>.</span></p></li><li><p><span>Aguarde a exibição do menu lateral direito.</span></p></li><li><p><span>Selecione </span><strong><span>Services</span></strong><span>.</span></p></li><li><p><span>Clique em </span><strong><span>TEM Call</span></strong><span>.</span></p></li><li><p><span>Selecione </span><strong><span>Check for updates</span></strong><span>.</span></p></li><li><p><span>Aguarde a conclusão do processo de atualização.</span></p></li><li><p><span>Ao finalizar, clique em </span><strong><span>Close</span></strong><span>.</span></p></li><li><p><span>O aplicativo </span><strong><span>Smart TEF</span></strong><span> deverá estar disponível na tela de aplicativos.</span></p></li></ol><h3><span>Problemas durante a atualização — Modelos X990 e DX8000</span></h3><p><span>Caso ocorram falhas ou problemas durante a atualização do terminal, entre em contato diretamente com o suporte da adquirente SiPag.</span></p><div><hr></div><h1><span>🔎 4. Localizando o aplicativo após a instalação</span></h1><p><span>Após concluir a instalação, acesse a tela inicial da Smart POS e localize o aplicativo </span><strong><span>Smart TEF</span></strong><span>.</span></p><p><strong><span>Atenção:</span></strong><span> para os terminais da adquirente Rede, o nome do aplicativo é **</span></p><!--EndFragment-->
</body>
</html># 🖥️ Desenvolvimento Elgin TEF Hub — Solução POS PIN

## 📌 O que é a solução POS PIN?

O **POS PIN Elgin** é uma solução de integração que conecta uma **Smart POS (maquininha inteligente de cartão)** ao sistema de PDV (Ponto de Venda) por meio do **Elgin TEF Hub**.

Nessa modalidade, a Smart POS funciona como o dispositivo responsável por realizar as transações de pagamento, enquanto o sistema de PDV gerencia a venda e envia automaticamente o valor da transação para a maquininha.

Dessa forma, o operador não precisa digitar manualmente o valor da venda na Smart POS, tornando o processo de pagamento mais rápido, seguro e integrado.

### 🔄 Como funciona a integração?

1. O operador realiza a venda no sistema de PDV.
2. O PDV envia os dados da transação ao Elgin TEF Hub.
3. O Elgin TEF Hub estabelece a comunicação com a aplicação Smart TEF instalada na Smart POS.
4. A Smart POS recebe o valor e inicia o processo de pagamento.
5. Após a conclusão da transação, o resultado é retornado ao sistema de PDV.

---

# 📱 1. Verifique os modelos de Smart POS homologados

Antes de iniciar o desenvolvimento e a implantação da solução, é importante verificar se o modelo de Smart POS utilizado pelo cliente está homologado para trabalhar com o Elgin TEF Hub.

Consulte abaixo a relação de adquirentes e dispositivos homologados:

<img width="350" height="550" alt="Smart POS homologadas" src="https://github.com/user-attachments/assets/dde09fc0-71d7-4f99-9a0c-861bc92dc786" />

> [!IMPORTANT]
> **Atenção: liberação prévia da aplicação**
>
> Para as adquirentes **PagSeguro, Stone e PicPay**, é necessário solicitar a liberação da aplicação Smart TEF junto à adquirência.
>
> Não se preocupe! A Elgin realiza esse processo para você.
>
> Para isso, é fundamental preencher corretamente todos os dados solicitados durante a abertura do pedido do cliente.

### Informações necessárias para liberação

| Adquirente | Informação necessária | Onde localizar | Prazo |
|---|---|---|---|
| **PagSeguro** | NS (Número de Série) | Atrás da bandeja de impressão do terminal. | 24 horas |
| **Stone** | StoneCode | Menu > Ajustes > Sobre. | 24 horas |
| **PicPay** | NS (Número de Série) | Atrás da bandeja de impressão do terminal. | 48 horas |

---

# 📲 2. Instalação do aplicativo Smart TEF

A instalação do aplicativo **Smart TEF** varia de acordo com a adquirente e o modelo da Smart POS utilizado.

Das adquirentes homologadas, somente **PagSeguro, Stone e PicPay** exigem uma liberação prévia junto à adquirência.

Para as demais adquirentes, o aplicativo está disponível diretamente na loja pública de aplicativos do terminal, não sendo necessária essa solicitação prévia.

Após a abertura do pedido, você receberá uma notificação no campo **Mensagens do pedido** e também por e-mail quando a aplicação estiver liberada para instalação.

## Escolha sua adquirente

Clique na adquirente correspondente ao terminal do seu cliente para consultar o procedimento de instalação:

- [[PagSeguro](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-pagseguro)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-pagseguro)
- [[Stone](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-stone)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-stone)
- [[PicPay](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-picpay)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-picpay)
- [[Cielo](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-cielo)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-cielo)
- [[Clover](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-clover)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-clover)
- [[GetNet](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-getnet)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-getnet)
- [[Rede](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-rede)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-rede)
- [[SafraPay](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-safrapay)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-safrapay)
- [[Vero](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-vero)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-vero)
- [[SiPag](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-sipag)](https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSMART-POS%5D-Ativa%C3%A7%C3%A3o-de-SMART-POS-em-Produ%C3%A7%C3%A3o#-sipag)

---

# 🔵 3. Procedimentos de instalação por adquirente

## 🔵 PagSeguro

### Como instalar o aplicativo

1. Na tela inicial da Smart POS, clique no ícone **Loja de apps**.
2. No campo de pesquisa, digite **Smart TEF**.
3. Localize o aplicativo e clique em **Baixar/Instalar**.
4. Aguarde a conclusão da instalação.

### Problemas durante a instalação

- Verifique se a aplicação já foi liberada no histórico do pedido. O prazo de liberação da PagSeguro é de até **24 horas**.
- Após a liberação, reinicie a Smart POS conectada à internet e consulte novamente a loja de aplicativos.
- Certifique-se de que o terminal esteja conectado à internet, preferencialmente por Wi-Fi, ou por meio do chip 5G.
- Verifique se a bateria possui carga suficiente.
- Se o aplicativo continuar indisponível após o prazo de liberação, entre em contato com o Suporte de Produção Elgin.

---

## 🟢 Stone

### Como instalar o aplicativo

Após a liberação da aplicação pela adquirência:

1. Certifique-se de que a Smart POS esteja conectada à internet.
2. Reinicie o terminal.
3. Aguarde a comunicação com a plataforma.
4. A aplicação Smart TEF será instalada automaticamente.

### Problemas durante a instalação

- Verifique se a aplicação já foi liberada no histórico do pedido. O prazo de liberação da Stone é de até **24 horas**.
- Após a liberação, reinicie o terminal conectado à internet.
- Certifique-se de que a conexão com a internet esteja funcionando corretamente.
- Verifique se a bateria possui carga suficiente.
- Se a instalação automática não ocorrer, entre em contato com o Suporte de Produção Elgin.

---

## 🟢 PicPay

### Como instalar o aplicativo

Após a liberação da aplicação pela adquirência:

1. Certifique-se de que a Smart POS esteja conectada à internet.
2. Reinicie o terminal.
3. Aguarde a comunicação com a plataforma.
4. A aplicação Smart TEF será instalada automaticamente.

### Problemas durante a instalação

- Verifique se a aplicação já foi liberada no histórico do pedido. O prazo de liberação do PicPay é de até **48 horas**.
- Após a liberação, reinicie a Smart POS conectada à internet.
- Certifique-se de que a conexão com a internet esteja funcionando corretamente.
- Verifique se a bateria possui carga suficiente.
- Se a instalação automática não ocorrer, entre em contato com o Suporte de Produção Elgin.

---

## 🔵 Cielo

### Como instalar o aplicativo

1. Acesse a aba **Apps** na Smart POS.
2. Localize o aplicativo **Smart TEF**.
3. Clique em **Instalar**.
4. Informe o usuário e a senha cadastrados no site da Cielo.
5. Clique em **Confirmar**.
6. Após a conclusão, o aplicativo Smart TEF estará disponível para utilização.

### Problemas durante a instalação

- Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com a Cielo.
- Durante a instalação, será solicitado o login e a senha cadastrados na Cielo. Em caso de problemas com essas credenciais, entre em contato diretamente com a adquirente.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

---

## 🟢 Clover

### Como instalar o aplicativo

1. Na tela inicial da Smart POS, abra o aplicativo **App Market**.
2. Pesquise por **Smart TEF**.
3. Localize o aplicativo e clique em **Instalar**.
4. Aguarde a conclusão do processo.

### Problemas durante a instalação

- Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com o suporte da Clover.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

---

## 🔴 GetNet

### Como instalar o aplicativo

1. Na Smart POS, acesse a loja de aplicativos **GetStore**.
2. No campo de pesquisa, digite **SMARTTEF**.
3. Localize o aplicativo Smart TEF.
4. Clique em **Instalar**.
5. Aguarde a conclusão da instalação.

> [!IMPORTANT]
> **Atenção:** na pesquisa da GetStore, digite o nome **SMARTTEF**, sem espaço entre as palavras.

### Problemas durante a instalação

- Caso a Smart POS não possua a GetStore disponível, entre em contato com a GetNet.
- Em alguns casos, a GetStore poderá solicitar usuário e senha. Essas credenciais são fornecidas pela adquirente.
- Caso tenha dúvidas sobre o acesso à loja, entre em contato diretamente com a GetNet.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o aplicativo, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

---

## 🔴 Rede

### Como instalar o aplicativo

1. Na tela inicial da Smart POS, abra a loja **Laranjinha Store**.
2. Clique no ícone da **lupa**, localizado no canto superior direito.
3. No campo de pesquisa, digite **Smart TEF MOBI**.
4. Localize o aplicativo e clique em **Instalar**.
5. Aguarde a conclusão da instalação.

### Problemas durante a instalação

- Caso a Smart POS não possua a Laranjinha Store disponível, entre em contato com a Rede.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF MOBI na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

---

## 🟠 SafraPay

### Como instalar o aplicativo

1. Na tela inicial da Smart POS, clique nos **três pontinhos**, localizados no canto superior direito.
2. Digite a função **9998**.
3. Selecione o aplicativo **SafraPay Store**.
4. Na loja, pesquise por **SMARTTEF**.
5. Localize o aplicativo **Smart TEF**.
6. Clique em **INSTALAR**.
7. Aguarde a conclusão do processo.

### Problemas durante a instalação

- Caso a Smart POS não possua a SafraPay Store disponível, entre em contato com a SafraPay.
- Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o SMARTTEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

---

## 🟣 Vero

### Como instalar o aplicativo

1. Na Smart POS, acesse a loja de aplicativos **Vero Store**.
2. Localize o aplicativo **Smart TEF**.
3. Clique em **INSTALAR**.
4. Aguarde a conclusão da instalação.

### Problemas durante a instalação

- Caso a Smart POS não possua a Vero Store disponível, entre em contato com a Vero.
- Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

---

## 🟦 SiPag

### Como instalar o aplicativo

O procedimento de instalação da SiPag varia de acordo com o modelo da Smart POS.

**Identifique o modelo do terminal e siga as instruções correspondentes.**

> [!IMPORTANT]
> **Atenção: modelos X990 e DX8000**
>
> Para os dispositivos **X990 e DX8000**, a SiPag não disponibiliza uma loja de aplicativos.
>
> Nesses modelos, o aplicativo Smart TEF é disponibilizado por meio de instalação nativa ou atualização do terminal, não sendo necessária a instalação manual pela loja.

### 📱 Modelo P2

1. Na tela de aplicativos da Smart POS, abra o **App Market**.
2. Pesquise por **Smart TEF**.
3. Localize o aplicativo e clique em **Instalar**.
4. Após a conclusão, o Smart TEF estará disponível na tela de aplicativos.

**Onde localizar o aplicativo?**

Acesse a tela de aplicativos da maquininha e procure pelo ícone Smart TEF.

Caso o aplicativo não esteja visível, siga o procedimento de atualização ou instalação correspondente ao modelo do terminal.

### Problemas durante a instalação — Modelo P2

- Caso a Smart POS não possua uma loja de aplicativos disponível, entre em contato com a SiPag.
- Se ocorrer algum erro ao acessar a loja ou durante a instalação, solicite suporte diretamente à adquirente.
- Certifique-se de que o terminal esteja conectado à internet.
- Verifique se a bateria possui carga suficiente.
- Caso não encontre o Smart TEF na loja, confirme se o modelo da Smart POS está homologado.
- Se o aplicativo continuar indisponível, entre em contato com o Suporte de Produção Elgin.

### 📱 Modelo X990

Nesse modelo, a atualização e disponibilização do aplicativo ocorrem automaticamente.

1. Certifique-se de que o terminal esteja ligado e com carga suficiente.
2. Conecte a Smart POS à internet, preferencialmente por Wi-Fi, ou utilize a rede móvel do chip.
3. Reinicie o terminal.
4. Aguarde alguns minutos para que a Smart POS se comunique com a plataforma e inicie o download da atualização.
5. A atualização ocorre em segundo plano, sem exibição de uma tela específica de carregamento.
6. Após a atualização, o aplicativo **Smart TEF** deverá estar disponível na tela de aplicativos.

### 📱 Modelo DX8000

1. Pressione o botão de **liga/desliga**.
2. Aguarde a exibição do menu lateral direito.
3. Selecione **Services**.
4. Clique em **TEM Call**.
5. Selecione **Check for updates**.
6. Aguarde a conclusão do processo de atualização.
7. Ao finalizar, clique em **Close**.
8. O aplicativo **Smart TEF** deverá estar disponível na tela de aplicativos.

### Problemas durante a atualização — Modelos X990 e DX8000

Caso ocorram falhas ou problemas durante a atualização do terminal, entre em contato diretamente com o suporte da adquirente SiPag.

---

# 🔎 4. Localizando o aplicativo após a instalação

Após concluir a instalação, acesse a tela inicial da Smart POS e localize o aplicativo **Smart TEF**.

**Atenção:** para os terminais da adquirente Rede, o nome do aplicativo é **