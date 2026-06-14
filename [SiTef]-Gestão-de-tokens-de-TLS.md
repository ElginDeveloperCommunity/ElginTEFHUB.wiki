## Olá parceiro de software e revenda TEF Elgin!

**Abaixo, apresentamos o passo a passo para habilitar um terminal no servidor após a realização da primeira transação no SiTef utilizando conectividade TLS Fiserv.**  

> [!IMPORTANT]
> Um terminal com status **PENDENTE DE APROVAÇÃO**, obtém o retorno **40905**, ao realizar transações.

## ✏️ Procedimento 


###  1️⃣ Acesse o portal SiTef Express
- **Faça login por meio do link https://sitefexpressadm.softwareexpress.com.br/sitefwebadm**

<img alt="Portal SiTef" src="https://github.com/user-attachments/assets/ceb40085-689b-4d8b-bf69-1e721620a079" />     


- **Realize a autenticação para acessar o sistema e validar suas credenciais:**    

<img alt="Autenticação" src="https://github.com/user-attachments/assets/aa83a456-e23b-41c9-b7e3-3b607d684407" />   


### 2️⃣ Localize o cadastro do cliente
 - **Acesse a interface de consulta de clientes por meio da opção:** **Clientes>Listar Clientes**

<img alt="Listagem de clientes" src="https://github.com/user-attachments/assets/a2ec14d1-f8b3-4441-a687-f1d6466ede5c" />


- **Insira uma das informações cadastrais do cliente, como nome da loja; código da loja ou CNPJ do estabelecimento; para realizar a busca e, em seguida, pressione Enter.:**
<img alt="Pesquisa de cadastro do cliente" src="https://github.com/user-attachments/assets/5748bde1-77f0-40cb-ab27-75d5d9df3913" />



- **Clique no NOME DO CLIENTE:**  
<img alt="Dados do cliente" src="https://github.com/user-attachments/assets/7ebe7526-3919-4691-92e4-732b60db0ec7" />



### 3️⃣ Liberação de Terminais

- **Após visualizar o cadastro do cliente, em VISUALIZAR CLIENTE INSTALADO, clique em Liberação de Terminais:**    

<img alt="Interface de liberação" src="https://github.com/user-attachments/assets/1b3481b5-e049-4222-bf02-f5af76d0b379" />  


- **Utilize a lista suspensa abaixo para exibir as lojas e selecione o código da loja correspondente ao cliente. Em seguida, clique em Pesquisar para listar os terminais disponíveis:**  

<img alt="Dropdown Loja" src="https://github.com/user-attachments/assets/b5592349-dd61-4531-ab2a-ae171297678c" />  



### 4️⃣ Aprovação de terminais pendentes:

- **Se todos os procedimentos descritos no processo: https://github.com/ElginDeveloperCommunity/ElginTEFHUB/wiki/%5BSITEF%5D-Configurando-TLS-no-PDV, tiverem sido realizados com sucesso o terminal estará disponível nesta listagem com o status PENDENTE DE APROVAÇÃO. Em seguida, clique em Aprovar para habilitar o terminal para uso em produção.**



> [!IMPORTANT]
> Sempre valide se o ID do terminal está correto.    

<img alt="Aprovação de token" src="https://github.com/user-attachments/assets/40a1fc5e-2c70-4dec-b8d5-4cbd07512404" />     


- **Após clicar em Aprovar, confirme a operação clicando em Sim.**
<img alt="Interface de aprovação" src="https://github.com/user-attachments/assets/2c7f8266-7b83-444b-bd9c-4470f4a2329e" />    

- **Ao final do processo, será exibida uma mensagem indicando o status da requisição:**    

<img alt="Confirmação" src="https://github.com/user-attachments/assets/7b2e5e84-a778-4334-bf64-91e0a890721d" />

---

### <ins>PRINCIPAIS DÚVIDAS:</ins>

**1.** Qual é o período de validade do token TLS Fiserv❓  
**Resposta: O token possui validade de 7 dias após sua criação no sistema de gestão de terminais. Após o registro do primeiro terminal, os demais deverão ser ativados em até 24 horas.**

**2.** É necessário homologar toda nova versão de Android para o TLS Fiserv ❓  
**Resposta: Não é necessário realizar nova homologação, desde que a alteração se restrinja ao fluxo de comunicação.**

**3.** Como reativar um terminal que parou de transacionar TLS Fiserv ❓  
**Resposta:  
➡️<ins>TERMINAIS WINDOWS:</ins> Para refazer registro de um terminal é necessário renomear ou excluir a pasta NaoExcluirControleCliSiTef, situada em C:\CLISITEF\NaoExcluirControleCliSiTef, gerar um novo token e seguir o fluxo normal de ativação.**   
➡️ **<ins>TERMINAIS ANDROID:</ins>** **Basta realizar a limpeza dos dados da aplicação.**

**4.** Se eu excluir um token de uma loja os terminais param de transacionar no TLS Fiserv❓   
**Resposta: Se os terminais já estiverem ativos a exclusão de token não causa nenhum impacto, pois os terminais somente utilizam o token em sua primeira transação de registro.**

**5.** Posso ter mais de 01 token aguardando registro em uma mesma loja TLS Fiserv?❓   
**Resposta: Não, por questões de segurança não é permitido mais de 1 token aguardando registro em uma mesma loja.**


---

Qualquer dúvida, estamos à disposição para ajudar no suporte, clicando [aqui](https://api.whatsapp.com/send/?phone=%2B5511998519559&text&type=phone_number&app_absent=0)
<br/>

Abraço e até a próxima.<br/>
Rafael Pessoa <br/>
Equipe TEF Hub