# ⚠️ GUIA DE SOBREVIVÊNCIA: LABORATÓRIO DO CAOS

> Bem-vindos à Engenharia de Resiliência.

Hoje, vocês não são apenas alunos. Vocês assumirão o papel de **SREs (Site Reliability Engineers)**. A missão de vocês é injetar falhas na infraestrutura do nosso clone da Netflix e observar como a arquitetura se defende.

Sigam os passos abaixo com atenção. **O Caos precisa ser controlado.**

---

## 🔧 PASSO 0: O Motor do Caos

Antes de rodarmos a infraestrutura, precisamos ligar o motor que vai orquestrar tudo.

1. Procure e abra o aplicativo **Docker Desktop** no computador do laboratório.
2. Aguarde alguns segundos até que ele inicie completamente (o ícone ficará verde ou o status mostrará `Engine running`).

---

## 🏗️ PASSO 1: Preparando a Infraestrutura

Vamos baixar o projeto para a sua máquina e garantir nosso **Estado Estável**.

1. Abra o terminal (PowerShell, CMD ou o próprio terminal do VS Code).
2. Baixe o laboratório do nosso repositório rodando o comando:

   ```bash
   git clone https://github.com/Vini1227/EngenhariadoCaos.git
   ```

3. Navegue até a pasta da aplicação da Netflix:

   ```bash
   cd LaboratorioCaos/DemoNetflix
   ```

4. Suba a infraestrutura completa rodando o comando mágico:

   ```bash
   docker-compose up -d
   ```

5. Abra o navegador e acesse:

   ```
   http://127.0.0.1
   ```

6. **Observação:** Olhe para o topo da tela. O painel deve estar **verde**, indicando `OPERACIONAL`, e o selo de qualidade do vídeo deve estar em `4K ULTRA HD`.

---

## 💥 PASSO 2: Escolha o seu Vetor de Ataque

Agora é a hora do caos. Escolha um dos cenários abaixo, copie o comando correspondente e cole no seu terminal. Assim que apertar Enter, **olhe imediatamente para o navegador!**

### 🟡 Cenário A: "O Engarrafamento" *(Injeção de Latência)*

Este ataque simula um congestionamento severo na rede da API de Vídeo (3 segundos de atraso).

**O Comando:**

```bash
docker run -it --rm -v /var/run/docker.sock:/var/run/docker.sock \
  gaiaadm/pumba netem --duration 30s delay --time 3000 api_video
```

**A Missão Visual:**
Observe o painel de telemetria ficar amarelo (`CONGESTIONADO`). Veja o sistema reagir sozinho aplicando a **Degradação Graciosa**: o selo de qualidade vai cair de 4K para SD para evitar que o vídeo trave. Após 30 segundos, o ataque cessa e o sistema se cura sozinho.

### 🔴 Cenário B: "O Apagão" *(Derrubando um Container)*

Este ataque simula a queima total de um servidor. Nós vamos assassinar o **Motor de Recomendação** sem aviso prévio.

**O Comando:**

```bash
docker run -it --rm -v /var/run/docker.sock:/var/run/docker.sock \
  gaiaadm/pumba kill --signal SIGKILL motor_recomendacao
```

**A Missão Visual:**
O painel de telemetria ficará vermelho imediatamente (`SOB ATAQUE`). Observe o **Fallback** em ação: em vez da tela do usuário ficar em branco ou dar Erro 500, a interface muda automaticamente para o *"Top 10 Global Fallback"*. O usuário continua navegando.

---

## ✅ PASSO 3: Curando o Sistema

Se você executou o "Cenário B", o seu container de recomendação foi destruído. Para trazer a arquitetura de volta à vida e deixar o ambiente pronto para o próximo teste, rode o comando de restauração:

```bash
docker-compose up -d
```

O orquestrador perceberá que está faltando um pedaço da infraestrutura e criará um servidor novo em menos de 1 segundo. Atualize o navegador (`F5`) e veja tudo voltar ao normal!

---

## 🔑 Regra de Ouro do Caos

> *"A falha é inevitável. O nosso trabalho é torná-la invisível."*