# Web Api
### Configurando projetos Web APIs para Autenticação e Autorização com Azure Active Directory 

## 1 - Registrar o Aplicativo Web API

No portal da Azure na seção de Registros de Aplicativo, selecione **+ Novo Registro** e preencha as informações conforme o exemplo abaixo:

- **Nome:** Informe o nome de sua aplicação
- **Quem pode usar este aplicativo ou acessar esta API?:** Contas somente neste diretório organizacional (somente Diretório Padrão – Único locatário)
- **URI de redirecionamento (opcional):** N/A (**As APIs da Web não precisam registrar um URI de redirecionamento porque nenhum usuário está conectado interativamente**)

![image](https://user-images.githubusercontent.com/28677288/214280867-48bc84ff-4709-484d-b012-707aac2952ef.png)


Na opção **Visão Geral** do registro do aplicativo, copie o **Application (client) ID / ID do aplicativo (cliente)** e mantenha em um bloco de notas que será utilizado posteriormente no appsettings.json do seu projeto.

Agora o próximo passo é expor os escopos da API, selecione a opção **Expor uma API** no menu lateral esquerdo e clique no link **Definir**

![image](https://user-images.githubusercontent.com/28677288/214282369-38a39415-38a7-4da2-8980-9a979267db10.png)

... e depois em **Salvar**

![image](https://user-images.githubusercontent.com/28677288/214282564-d2f518f2-1d25-4933-93b9-abe59343ea29.png)

Em seguida vamos definir um escopo de acesso do usuário, na página **Expor uma API** clique na opção **+ Adicionar um escopo**. Preencha as informações conforme a imagem abaixo:

![image](https://user-images.githubusercontent.com/28677288/214284008-e4af8795-fa9d-43f5-805a-9462b3267d3f.png)

Clique em **Adicionar Escopo** para salvar.

**Explicando os campos do formulário:**

- **Nome do Escopo:** Deve definir a finalidade do escopo e o recomendado é seguir o padrão **recurso.operação.limitação**. Esse escopo irá compor a url da api, como exemplo **api://bdc9ca91-28b5-4ca4-82df-6d1096b2398f/access_as_user**
- **Quem pode consentir?:** Administradores e usuários, ou se for privilégios mais altos, marque **Somente administradores**
- **Nome de exibição do consentimento do administrador:** É o título do consentimento exibido para os administradores
- **Descrição de consentimento do admininistrador:** É a descrição detalhada do consentimento para os administradores
- **Nome de exibição do consentimento do usuário:** É o título do consentimento exibido para os usuários
- **Descrição de consentimento do usuário:** É a descrição detalhada do consentimento para os usuários
- **Estado:** Habilita ou Desabilita o escopo

Copie a **url do escopo** em bloco de notas junto com o **Application Client Id**, que será utilizado nos próximos passos...


## 2 - Configurar projeto Web API

No appsettings.json de seu projeto adicione a seção **AzureAd**, e substitua as seguintes chaves e valores:

`"AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "Domain": "seudominiooutlook.onmicrosoft.com",
    "TenantId": "<<Id do diretório>>",
    "ClientId": "<<Id do registro do aplicativo>>",
    "Scopes": "access_as_user"
  },`

* **Domain:** Obtenha o domínio na seção Active Directory no seu portal da Azure
* **TenantId:** Obtenha o Id na seção Active Directory no seu portal da Azure
* **ClientId:** É o Id do aplicativo criado no passo [[1 - Registrar o Aplicativo Web API]]
* **Scopes:** Patch do escopo que criamos, para mais escopos, separe-os por vírgula (**,**)

Seu projeto API deve ter o pacote **Microsoft.Identity.Web** importado, caso não tenha utilize o Gerenciador de pacotes para importar a dependência.

No arquivo **Program.cs** adicione o trecho do código conforme a imagem abaixo:

![image](https://user-images.githubusercontent.com/28677288/214291093-fa4eeb41-4efb-4557-98ab-75a445dd8773.png)

`builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddMicrosoftIdentityWebApi(builder.Configuration.GetSection("AzureAd"));`              

