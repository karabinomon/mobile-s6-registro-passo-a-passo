# Tutorial: Criando um Consultor de Bancos Nativo com Ktor

Neste guia, vamos construir passo a passo uma aplicação Android que consome dados da BrasilAPI. O objetivo é entender como realizar requisições HTTP de forma assíncrona dentro do ciclo de vida de uma Activity.

## Passo 1: Permissões e Dependências

Antes de codificar, precisamos preparar o terreno para a internet e para a biblioteca de rede.

1. Abra o arquivo ``AndroidManifest.xml`` e adicione a permissão de internet acima da tag ``<application>``:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```


2. No **Android Studio Panda 2**, utilize a interface de gerenciamento de dependências para adicionar o Ktor:

* Vá ao menu File > Project Structure.

* No painel à esquerda, selecione Dependencies.

* Certifique-se de que o módulo app está selecionado.

* Clique no ícone de + e selecione Library Dependency.

* Pesquise e adicione as seguintes bibliotecas na versão 2.3.13:

    * io.ktor:ktor-client-core

    * io.ktor:ktor-client-android

## Passo 2: Estrutura da Interface (Design)

Abra o arquivo ``activity_main.xml`` e mude para a aba Design. Arraste os componentes e configure as propriedades:

1. **Campo de Entrada (EditText):** Arraste um **Plain Text**. ID: ``buscaEditText``. Apague o conteúdo de ``text`` e no ``hint`` coloque Código do banco. Defina as margens para o topo e laterais.

2. **Botão de Ação (Button):** Arraste um **Button** abaixo do EditText. ID: ``buscarBancoButton``. No ``text`` coloque ``Buscar``. Conecte o topo à base do EditText.

3. **Área de Resultado (TextView):** Arraste um **TextView** abaixo do botão. ID: ``informacaoBancoTextView``. No ``text`` coloque ``Buscando dados ....`` Conecte o topo à base do botão.

## Passo 3: Variáveis e Inicialização na MainActivity

Dentro da sua ``MainActivity``, declare as variáveis globais para os componentes de interface.

* Declare as variáveis como ``private lateinit var`` antes do ``onCreate``.

* **Importante:** Vá para o final da função ``onCreate`` (mas ainda dentro das chaves da função) e utilize o ``findViewById`` para inicializar cada variável com os IDs criados no Passo 2.

## Passo 4: Função de Busca e Teste Inicial

Crie a função principal que conversa com a API fora do ``onCreate``.

1. Crie a função ``private suspend fun buscarDados(bankCode: Int = 1)``.

2. Instancie o cliente: ``val client = HttpClient(Android)``.

3. Faça a requisição: ``val response = JSONObject(client.get("URL_DA_API/$bankCode").body<String>())``.

4. Atualize a tela: ``informacaoBancoTextView.text = response.getString("fullName")``.

**Teste de Validação:**
Agora, volte ao final da sua função ``onCreate`` (logo após os ``findViewById``) e adicione:
```kotlin
lifecycleScope.launch {
    buscarDados()
}
```

Execute o aplicativo. Se tudo estiver correto, o app deve abrir e já exibir o nome "BANCO DO BRASIL S.A." automaticamente.

Passo 5: Criando a Função de Clique (``buscarDadosNoClick``)

Crie a função que será acionada pelo botão:

1. Crie ``private fun buscarDadosNoClick(view: View)``.

2. Abra um escopo de corrotina: ``lifecycleScope.launch { ... }``.

3. Chame ``buscarDados``, passando o valor do ``EditText`` convertido: ``buscarEditText.text.toString().toInt()``.

**Passo 6: Finalizando o Botão**

Para concluir a aplicação, você deve vincular a função de clique ao componente visual.

1. No final do seu ``onCreate``, adicione o listener de clique ao botão:
```kotlin
buscarBancoButton.setOnClickListener(::buscarDadosNoClick)
```

**Dicas de Depuração**

* Se o app fechar ao clicar no botão sem digitar nada, é porque o campo está vazio e não pode ser convertido para número.

* Utilize o Logcat para ver se a API está retornando erro de "Not Found" para códigos de banco inexistentes.
