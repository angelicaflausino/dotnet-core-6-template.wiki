# Azure Active Directory para organizações

## 1 - Registrar o Aplicativo

No portal da Azure na seção de Registros de Aplicativo, selecione **+ Novo Registro** e preencha as informações conforme o exemplo abaixo:

- **Nome:** Informe o nome de sua aplicação
- **Quem pode usar este aplicativo ou acessar esta API?:** Contas somente neste diretório organizacional (somente Diretório Padrão – Único locatário)
- **URI de redirecionamento (opcional):** Web

![image](https://user-images.githubusercontent.com/28677288/214037202-11dd3659-04e8-4c4a-9991-2f68fd953e7e.png)

No opção **Visão Geral** do registro do aplicativo, copie o **Application (client) ID / ID do aplicativo (cliente)** e mantenha em um bloco de notas que será utilizado posteriormente no appsettings.json do seu projeto.

Navegue até a opção **Autenticação** clique em **Adicionar uma plataforma**, no menu lateral direito selecione **Web**.

![image](https://user-images.githubusercontent.com/28677288/214038634-a7b0d8cf-b8e2-4669-b376-0f995fafdc09.png)

Preencha os seguintes campos conforme o encaminhamento de portas do seu projeto, conforme o exemplo abaixo:

1. **URIs de Redirecionamento:** https://localhost:44321/
2. **URL de logoff:** https://localhost:44321/logout
3. **Concessão implícita e fluxos híbridos:** Marque a opção **Tokens de ID (usados para fluxos implícitos e híbridos)**

![image](https://user-images.githubusercontent.com/28677288/214039923-966dfb3b-bb11-47c2-a046-b424b3288395.png)

Selecione **Configurar**




