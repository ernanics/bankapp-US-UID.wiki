# Let's Start
**Passo 1 - Instalar plug-in do US-UID no Eclipse**
* No Eclipse, clique em **Help**->**Install New Software**. Clique em **Add Repository**. No campo **Name** informe **Scenario** e no campo **Location** informe **http://agil.inf.ufsc.br/us/site-plugin/**. Adicionado o local, prossiga com o processo normal de instalação de um plug-in no Eclipse. Ao final da instalação será necessário reiniciar o eclipse.

# ATENÇÃO: Este plug-in funciona somente em ambientes Linux, Unix e MacOS.

**Passo 2 - Criando o projeto no Eclipse**
* No Eclipse, baixe o master do Projeto e crie um branch chamado: **US-UIDEx002**.
> Como criar o projeto no Eclipse?
> Clique com o botão direito no **Project Explorer**, no menu de contexto clique em **Import**, escolha a opção **Project from Git** e clique em **Next**. Na sequência, escolha a opção **Clone URI**.No campo **URI** informe: https://github.com/ernanics/bankapp-US-UID.git. Clique em **Next**, **Next**, **Next**.
>
> Feito o clone do repositório, selecione a opção **Import using the New Project wizard** e clique em **Finish**
>
> No **Project Wizard** selecione a opção **Java Project** e clique em **Next**.
>
> Desmarque a opção **Use default location** e preencha o campo **Location** com o caminho onde o Eclipse fez o clone do projeto Git, por exemplo: C:\Users\username\git\bankapp-US-UID, automaticamente o campo **Project name** será preenchido com bankapp-US-UID. Clique em **Finish**
>
> No **Project Explorer**, clique com o botão direito sobre o projeto. No menu de contexto clique em: **Build Path** -> **Configure Build Path**. Verifique se a Library JUnit está adicionado ao projeto, se não estiver: Clique em **Add Library**, selecione **JUnit**, clique em **Next** e selecione **JUnit4**. Verifique também se o arquivo **us.jar** da pasta **dependencies** do projeto também estão no build path. Caso não esteja, clique em **Add JARSs...**, abra a pasta **dependencies** do projeto **bankapp-US-UID** e adicione o arquivo **us.jar** ao **build path**.
>
> Finalizada a configuração, faça um **clean** no projeto (**Project**-> **Clean**).
>
> Agora clique com o botão direito sobre o projeto. No menu de contexto acione: **Team**->**Switch To**->**New Branch...**
>
> Preencha o campo **Branch name** com **US-UIDEx002** e clique em **Finish**
>
> Pronto! O Projeto está configurado e você está trabalhando no seu próprio branch.