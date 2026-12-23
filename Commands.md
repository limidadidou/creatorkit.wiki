# Wiki — `create.exe`

Ferramenta CLI e Windows Forms em C# (.NET Framework 4.8) para orquestrar editores, motores de IA conversacional, caracteres personalizados, mini livros, notificações e módulos de rede (servidores e clientes).

---

## Compilação

O projeto foi pensado para compilar diretamente com `csc` (compatível com C# 5 do .NET 4.8), referenciando os assemblies do WebView2 quando usados na criação de interfaces.

```bat
csc /reference:Microsoft.Web.WebView2.Core.dll /reference:Microsoft.Web.WebView2.WinForms.dll create.cs
```

---

## Referência de Comandos (CLI)

### Criar / Configurar (`new`)

| Comando | Descrição | Formato gerado |
| :--- | :--- | :--- |
| `create.exe new interface` | Editor visual de interfaces com regras/eventos | `.projeto` |
| `create.exe new notif` | Criador de notificações de bandeja (tray) | `.notif` |
| `create.exe new ia` | Estúdio interativo de treino e RLHF | `.ia` |
| `create.exe new char` | Editor de matriz de caracteres estilo EUDC | `.char` |
| `create.exe new book` | Criador de mini livros multipágina | `.book` |
| `create.exe new connection` | Configurador de ligações cliente (TCP, FTP, HTTP) | `.conn` |
| `create.exe new tcp` | Configurador de servidor TCP | `.tcp` |
| `create.exe new http` | Configurador de servidor HTTP | `.http` |
| `create.exe new telnet` | Configurador de servidor Telnet com comandos | `.telnet` |
| `create.exe new ftp` | Configurador de simulador de servidor FTP | `.ftp` |

### Executar (`based on`)

| Comando | Descrição |
| :--- | :--- |
| `create.exe interface based on <ficheiro.projeto>` | Executa uma interface guardada |
| `create.exe notif based on <ficheiro.notif>` | Dispara uma notificação no sistema |
| `create.exe ia based on <ficheiro.ia>` | Abre o chat com um modelo treinado |
| `create.exe char based on <ficheiro.char>` | Visualiza o caractere EUDC |
| `create.exe book based on <ficheiro.book>` | Abre o leitor do mini livro |
| `create.exe connection based on <ficheiro.conn>` | Executa a ligação cliente configurada |
| `create.exe tcp based on <ficheiro.tcp>` | Inicia o servidor TCP |
| `create.exe http based on <ficheiro.http>` | Inicia o servidor HTTP |
| `create.exe telnet based on <ficheiro.telnet>` | Inicia o servidor Telnet |
| `create.exe ftp based on <ficheiro.ftp>` | Inicia o simulador FTP |

---

## Módulos e Arquitetura

* **Orquestração (`ProgramMainExecutor`):** Interpreta os argumentos `new` e `<tipo> based on <ficheiro>`, inicializa os estilos visuais e encaminha para o subsistema correspondente.
* **IA Conversacional (`ConversationalGenerativeAI` & `MiniIATreinamentoForm`):** Mantém memória associativa, regras diretas (`=`), significados variáveis (`createsign`), feedback de reforço (RLHF) e importação/exportação em `.ia`.
* **Caracteres EUDC (`EudcCharEditorForm`):** Grelha interativa 16×16 exportada em linhas binárias (`0`/`1`) com nome/código no cabeçalho.
* **Mini Livro (`MiniBookEditorForm`):** Suporta metadados (`TITLE:`, `AUTHOR:`) e separadores de página (`===PAGE===`), com editor e leitor paginado.
* **Interfaces (`MiniEditorForm` & `WmpHostControl`):** Canvas com arrastar/largar, controlos WinForms, alojamento WMP via `AxHost` e suporte a `WebView2`.
* **Notificações (`MiniNotifEditorForm` & `ProgramExecutarNotificacao`):** `NotifyIcon` com balão e menu de contexto baseado nos botões definidos.
* **Servidores de Rede (`ServidorConfigForm` & `ProgramExecutarServidores`):** Implementações para TCP, HTTP (`HttpListener`), Telnet (mapa `comando --------> resposta`, controlo de eco/backspace) e FTP básico.
* **Conexões Cliente (`ConnectionConfigForm`):** Dispara pedidos TCP, abre um explorador de listagem FTP e recolhe o código fonte HTTP através de um navegador oculto.

---

## Formatos de Ficheiro

### `.book`

```text
TITLE:Limited
AUTHOR:Limi2017
===PAGE===
Hello, you are an
===PAGE===
Happy coder!
```

### `.telnet`

```text
2323
help --------> Comandos disponíveis: help, info, sair
info --------> Servidor Telnet Dinâmico em C#
```

### `.conn`

```text
HTTP
127.0.0.1
8080
Olá Servidor
```

---

## Notas e Resolução de Problemas

* **Duplicação de caracteres / Backspace no Telnet:** Verificar o alinhamento entre o eco local do cliente Telnet e o eco enviado pelo servidor em `ExecutarTelnet`, bem como o tratamento de `ASCII 8` / `127`.
* **Leitura de `.book` sem texto visível:** Confirmar a ordem de `Dock` no leitor (`Fill` antes de `Bottom`/`Top`), `WordWrap = true` e normalização de quebras de linha (`Environment.NewLine`).
* **Exceções nulas em formulários de configuração:** Validar `SelectedItem` / `SelectedIndex` nas `ComboBox` antes de chamar `.ToString()`.