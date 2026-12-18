# Desafio de Cibersegurança: Phishing com Social Engineering Toolkit (SET)

> Projeto desenvolvido como entrega do desafio de Cibersegurança da [DIO](https://www.dio.me/).

## ⚠️ Aviso legal e ético

Este projeto foi realizado **exclusivamente em ambiente de laboratório controlado** (máquina virtual Kali Linux, rede local isolada, usando uma página fictícia e credenciais de teste criadas pelo próprio autor). **Nenhuma pessoa real foi alvo e nenhum site de terceiros foi atacado.**

Phishing é crime no Brasil (Lei nº 12.737/2012 e Lei Geral de Proteção de Dados — LGPD). O objetivo deste repositório é **puramente educacional**: entender como o ataque funciona na prática para saber identificá-lo e se defender dele. **Não reproduza isto fora de um ambiente de testes, contra sistemas ou pessoas sem autorização explícita.**

## 🎯 Objetivo

Utilizar o módulo **Credential Harvester** do **Social Engineering Toolkit (SET)** para servir uma página de login falsa e demonstrar, em laboratório, como um ataque de engenharia social captura as credenciais que a vítima digita.

## 🛠️ Ambiente e ferramentas

| Item | Detalhe |
|---|---|
| Sistema | Kali Linux (máquina virtual no VirtualBox) |
| Ferramenta | Social Engineer Toolkit (`setoolkit` / módulo *Credential Harvester*) |
| Página alvo | Página de login **fictícia** (`TesteSocial`) criada para o laboratório |
| IP do servidor | `10.0.2.15` (IP interno da própria VM) |
| Vítima | A própria VM (navegador Firefox acessando o servidor local) |

## 📋 Passo a passo executado

### 1. Abertura do SET e navegação pelos menus
No terminal, iniciei a ferramenta e segui o caminho do ataque:

```
sudo setoolkit
→ 1) Social-Engineering Attacks
→ 2) Website Attack Vectors
→ 3) Credential Harvester Attack Method
→ 2) Site Cloner
```

### 2. Definição do alvo
- **IP para onde as credenciais retornam:** `10.0.2.15` (padrão, IP da própria VM).
- **URL a clonar:** a página de login do laboratório.

> **Observação técnica (aprendizado importante):** a primeira tentativa de clonar diretamente o `facebook.com` falhou com o erro *"Unable to clone this specific site"*. Isso acontece porque sites modernos (como o Facebook) têm proteções contra clonagem automática (JavaScript dinâmico, detecção de bots, certificados modernos) que o SET, uma ferramenta mais antiga, não contorna. Por isso — e para manter o teste **100% dentro do laboratório, sem tocar em serviços de terceiros** — criei uma página de login **fictícia própria** (`TesteSocial`) e a usei como alvo do clone. O conceito demonstrado é exatamente o mesmo.

### 3. Servidor de phishing no ar
Com a página clonada, o Credential Harvester subiu o servidor na porta 80, aguardando a vítima:

```
[*] The Social-Engineer Toolkit Credential Harvester Attack
[*] Credential Harvester is running on port 80
[*] Information will be displayed to you as it arrives below:
```

### 4. A vítima acessa a página falsa
No navegador da VM, acessei `http://10.0.2.15/` e a página de login falsa foi exibida.

![Página falsa servida pelo SET](images/02-pagina-falsa.png)

### 5. A vítima digita as credenciais
Preenchi o formulário com um e-mail e uma senha **de teste** e cliquei em *Entrar*.

![Credenciais de teste preenchidas](images/03-credenciais-preenchidas.png)

### 6. Captura das credenciais
No instante em que o formulário foi enviado, o SET capturou e exibiu os dados no terminal:

```
[*] WE GOT A HIT! Printing the output:
POSSIBLE USERNAME FIELD FOUND: email=isabela@gmail.com
POSSIBLE PASSWORD FIELD FOUND: pass=testeisabela01
[*] WHEN YOU'RE FINISHED, HIT CONTROL-C TO GENERATE A REPORT.
```

![Credenciais capturadas no terminal](images/04-credenciais-capturadas.png)

## 🧠 Como o ataque funciona (resumo)

1. O atacante **clona** uma página de login legítima (ou cria uma idêntica).
2. Hospeda essa cópia em um servidor sob seu controle e **engana a vítima** para que a acesse (link por e-mail, SMS, QR Code, domínio parecido etc.).
3. A vítima, achando que é o site real, **digita usuário e senha**.
4. O formulário envia os dados para o servidor do atacante, que os **registra** — e normalmente redireciona a vítima para o site verdadeiro, para não levantar suspeitas.

## 🛡️ Como se defender

- **Confira sempre a URL** antes de digitar login/senha (domínio, erros de escrita, `http` sem cadeado).
- **Ative a verificação em dois fatores (2FA)** — mesmo que a senha vaze, o acesso fica bloqueado.
- Use um **gerenciador de senhas**: ele não preenche automaticamente em domínios falsos, o que serve de alerta.
- Desconfie de mensagens com **senso de urgência** ("sua conta será bloqueada!").
- Nunca acesse sites sensíveis por **links** recebidos — digite o endereço você mesmo.

## 🗂️ Estrutura do repositório

```
desafio-phishing-setoolkit/
├── README.md
└── images/
    ├── 02-pagina-falsa.png
    ├── 03-credenciais-preenchidas.png
    └── 04-credenciais-capturadas.png
```

## 📚 Referências

- [Repositório-base do desafio (DIO)](https://github.com/cassiano-dio/cibersecurity-desafio-phishing)
- Slide da aula: *Criando um Phishing com Kali Linux*
- [Social Engineer Toolkit (SET) — repositório oficial](https://github.com/trustedsec/social-engineer-toolkit)
- [Documentação do GitHub](https://docs.github.com/pt) · [Guia de Markdown](https://docs.github.com/pt/get-started/writing-on-github)

---

Projeto educacional desenvolvido para o desafio de Cibersegurança da DIO.
