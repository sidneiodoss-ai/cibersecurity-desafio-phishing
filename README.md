# Simulação de Phishing com Kali Linux (SET)

Este repositório documenta o desafio prático de criação de um ambiente controlado de phishing utilizando o **Kali Linux** e o **Social-Engineer Toolkit (SET)**, desenvolvido durante a formação em Cibersegurança da DIO.

> **Aviso Legal:** Este projeto tem fins estritamente educacionais e foi executado em ambiente virtualizado isolado. O uso dessas técnicas sem autorização prévia é ilegal.

## Ferramentas Utilizadas
* **Sistema Operacional:** Kali Linux
* **Framework:** Social-Engineer Toolkit (`setoolkit`)
* **Rede:** Interface local (`ifconfig` / `ip a`)

## Passo a Passo da Execução

1. **Acesso privilegiado e inicialização da ferramenta:**
   ```bash
   sudo su
   setoolkit
   ```
2. **Configuração do vetor de ataque no menu do SET:**
   * Selecione `1` — **Social-Engineering Attacks**
   * Selecione `2` — **Website Attack Vectors**
   * Selecione `3` — **Credential Harvester Attack Method**
   * Selecione `2` — **Site Cloner**
3. **Definição do IP e da URL alvo:**
   * Informe o endereço IP da máquina atacante (obtido via `ifconfig`).
   * Insira a URL de referência utilizada para clonagem em laboratório (ex.: `http://www.facebook.com`).
4. **Teste e Captura:**
   * Ao acessar o IP do servidor local pelo navegador da máquina de teste e inserir dados fictícios, as credenciais são interceptadas diretamente no terminal do Kali Linux.

## Resultados
*(Insira aqui as capturas de tela salvas na sua pasta `/images`)*
![Captura de credenciais](images/resultado.png)

## Medidas de Prevenção e Mitigação
* **Autenticação Multifator (MFA):** Impede o acesso mesmo que a senha seja comprometida.
* **Verificação de URL e Certificados (HTTPS):** Conferir o domínio exato antes de inserir dados sensíveis.
* **Conscientização (Security Awareness):** Treinamento contínuo para identificar e-mails e links suspeitos.
