# Projeto GitOps na Prática: Online Boutique com ArgoCD

## Objetivo

O desenvolvimento moderno de aplicações exige entregas que sejam rápidas, seguras e escaláveis. Empresas como Netflix e Nubank utilizam plataformas como o Kubernetes para orquestrar centenas ou milhares de contêineres de forma eficiente e resiliente.

Ao mesmo tempo, a prática de **GitOps** surgiu para tornar os processos de implantação mais auditáveis, previsíveis e versionados, utilizando o Git como a única fonte de verdade para a infraestrutura e as aplicações.

Este projeto é uma **imersão prática** nesse universo, propondo a implantação automatizada de uma aplicação de microserviços. Utilizando ferramentas como GitHub, Rancher Desktop (com Kubernetes) e ArgoCD, o objetivo é vivenciar na prática como as empresas modernas operam em ambientes cloud-native, realizando deploys de forma segura e automatizada a partir de um `git push`.

## Pré-requisitos

Antes de começar, garanta que os seguintes softwares estão instalados e configurados:
* Rancher Desktop com Kubernetes habilitado.
* `kubectl` configurado e o comando `kubectl get nodes` funcionando corretamente.
* Git instalado localmente.
* Uma conta no GitHub.

## Ferramentas e Arquivos Utilizados

### Ferramentas
* **GitHub:** Serviu como a "fonte da verdade", armazenando os manifestos Kubernetes que descrevem o estado desejado da aplicação.
* **Rancher Desktop:** Forneceu o cluster Kubernetes local de forma simples e rápida.
* **Kubernetes:** Atuou como a plataforma de orquestração, responsável por executar e gerenciar os contêineres da aplicação.
* **ArgoCD:** Ferramenta de GitOps que automatizou a sincronização entre o repositório Git e o cluster Kubernetes.

### Arquivo de Manifesto Principal
O coração da implantação é um único arquivo de manifesto YAML que define todos os recursos Kubernetes para a aplicação **Online Boutique**. Este arquivo, `kubernetes-manifests.yaml`, foi obtido do repositório oficial do Google Cloud Platform, que pode ser encontrado [aqui](https://github.com/GoogleCloudPlatform/microservices-demo).

## Passo a Passo da Implementação

Aqui estão as etapas detalhadas para replicar o projeto.

### 1. Preparação do Repositório GitOps
1.  Crie um novo repositório público no GitHub (ex: `gitops-microservices`).
2.  Dentro do repositório, crie a seguinte estrutura de arquivos: `k8s/online-boutique.yaml`.
3.  Popule o arquivo `online-boutique.yaml` com o conteúdo do manifesto original da aplicação.

### 2. Instalação do ArgoCD
1.  Crie o namespace para o ArgoCD:
    ```bash
    kubectl create namespace argocd
    ```
2.  Aplique o manifesto de instalação:
    ```bash
    kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
    ```

### 3. Acesso à Interface Web do ArgoCD
1.  Abra um **novo terminal** e execute o `port-forward` para expor a interface.
    ```bash
    kubectl port-forward svc/argocd-server -n argocd 8081:443
    ```
2.  Obtenha a senha inicial. Abra um **terceiro terminal** e execute (para Windows/PowerShell):
    ```powershell
    $encodedPassword = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
    [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($encodedPassword))
    ```
3.  Acesse `https://localhost:8081` e faça login com o usuário `admin` e a senha obtida.

### 4. Criação da Aplicação no ArgoCD
1.  Na UI do ArgoCD, clique em **+ NEW APP**.
2.  Preencha os campos com as seguintes informações:
    * **Application Name:** `online-boutique`
    * **Project:** `default`
    * **Sync Policy:** `Automatic`
    * **Repository URL:** A URL do seu repositório Git (ex: `https://github.com/SEU-USUARIO/gitops-microservices.git`).
    * **Revision:** `HEAD`
    * **Path:** `k8s`
    * **Cluster URL:** `https://kubernetes.default.svc`
    * **Namespace:** `default`
3.  Clique em **CREATE** para finalizar.

### 5. Sincronização e Verificação
1.  Observe o status da aplicação no dashboard do ArgoCD. O objetivo é aguardar até que o status mude para **Healthy** e **Synced**.
2.  Para acompanhar a criação dos pods em tempo real, use o comando:
    ```bash
    kubectl get pods --watch
    ```

### 6. Acesso à Aplicação Online Boutique
1.  Abra um **novo terminal** e execute um `port-forward` para o serviço de frontend:
    ```bash
    kubectl port-forward svc/frontend-external 8090:80
    ```
2.  Acesse a loja no seu navegador através do endereço: `http://localhost:8090`.

## Resultado Esperado

Ao final do projeto, os seguintes resultados devem ser alcançados. É recomendado adicionar prints de tela para cada um destes pontos como evidência.

1.  **Cluster Local Ativo:** O comando `kubectl get nodes` mostra o cluster do Rancher Desktop em estado "Ready".
2.  **Repositório Git Configurado:** O repositório no GitHub existe com a estrutura de arquivos correta.
3.  **ArgoCD Sincronizado:** A aplicação `online-boutique` aparece na interface do ArgoCD com os status `Healthy` e `Synced`.
4.  **Aplicação em Execução:** A página da loja "Online Boutique" é carregada com sucesso no navegador.

## Opcional: Testando o Fluxo GitOps

Uma vez que tudo esteja a funcionar, pode-se testar o fluxo de automação:
1.  Edite o arquivo `k8s/online-boutique.yaml` no seu repositório.
2.  Encontre um `Deployment` (por exemplo, o `frontend`) e altere o campo `replicas` de `1` para `3`.
3.  Faça o commit e o push da alteração para o GitHub.
4.  Observe a interface do ArgoCD. Em instantes, ele detectará a mudança e aplicará a alteração, criando dois novos pods para o frontend automaticamente.

## Limpeza do Ambiente

Para parar e remover os recursos criados:
1.  **Remover a Aplicação:** Na interface do ArgoCD, clique no botão **DELETE** no card da aplicação `online-boutique`.
2.  **Parar os Port-Forwards:** Vá aos terminais onde os comandos `port-forward` estão a ser executados e pressione `Ctrl + C`.
3.  **Desligar o Cluster:** No ícone do Rancher Desktop, selecione a opção "Shutdown" ou "Quit".
