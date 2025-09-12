# Projeto GitOps na Prática: Online Boutique com ArgoCD

Este repositório contém os manifestos Kubernetes para implantar a aplicação de microserviços "Online Boutique", gerenciada através de um fluxo GitOps com ArgoCD.

O objetivo deste projeto é demonstrar a implantação de um conjunto de microserviços (a aplicação Online Boutique) em um cluster Kubernetes local (utilizando Rancher Desktop). A implantação é gerenciada através de práticas GitOps, utilizando o ArgoCD para sincronizar o estado do cluster com as definições de manifesto armazenadas neste repositório no GitHub.

## Pré-requisitos

Antes de começar, garanta que os seguintes softwares estão instalados e configurados:
* Rancher Desktop com Kubernetes habilitado.
* `kubectl` configurado e o comando `kubectl get nodes` funcionando corretamente.
* Git instalado localmente.
* Uma conta no GitHub.

## Passo a Passo da Implementação

Aqui estão as etapas detalhadas para replicar o projeto.

### Passo 1: Preparação do Repositório GitOps

O repositório Git é a nossa "fonte da verdade". Este repositório deve conter apenas os manifestos que descrevem o estado desejado da nossa aplicação no cluster.

1.  Crie um novo repositório público no GitHub (este repositório que você está a ler).
2.  Dentro do repositório, crie a seguinte estrutura de arquivos: `k8s/online-boutique.yaml`.
3.  Popule o arquivo `online-boutique.yaml` com o conteúdo do manifesto original da aplicação, localizado em `microservices-demo/release/kubernetes-manifests.yaml` do repositório do Google Cloud Platform.

### Passo 2: Instalação do ArgoCD

O ArgoCD é a ferramenta que irá automatizar a sincronização between o nosso repositório e o cluster.

1.  Crie um namespace dedicado para o ArgoCD no cluster:
    ```bash
    kubectl create namespace argocd
    ```

2.  Aplique o manifesto de instalação oficial do ArgoCD:
    ```bash
    kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
    ```

### Passo 3: Acesso à Interface Web do ArgoCD

Para configurar o ArgoCD, precisamos de aceder à sua interface web.

1.  Abra um **novo terminal** e execute o `port-forward` para expor a interface. Usar uma porta alternativa como `8081` pode evitar conflitos.
    ```bash
    kubectl port-forward svc/argocd-server -n argocd 8081:443
    ```

2.  Obtenha a senha inicial do administrador. Abra um **terceiro terminal** e execute (para Windows/PowerShell):
    ```powershell
    # Salva a senha codificada numa variável
    $encodedPassword = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
    
    # Decodifica e exibe a senha
    [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($encodedPassword))
    ```

3.  Acesse `https://localhost:8081` no seu navegador e faça login com o usuário `admin` e a senha obtida.

### Passo 4: Criação da Aplicação no ArgoCD

Agora, vamos ensinar ao ArgoCD sobre a nossa aplicação e onde encontrar os seus manifestos.

1.  Na interface do ArgoCD, clique em **+ NEW APP**.
2.  Preencha o formulário com as seguintes informações:
    * **Application Name:** `online-boutique`
    * **Project:** `default`
    * **Sync Policy:** `Automatic`
    * **Repository URL:** A URL do seu repositório Git (ex: `https://github.com/SEU-USUARIO/gitops-microservices.git`).
    * **Revision:** `HEAD`
    * **Path:** `k8s`
    * **Cluster URL:** `https://kubernetes.default.svc`
    * **Namespace:** `default`
3.  Clique em **CREATE** para finalizar a criação da aplicação.

### Passo 5: Sincronização e Verificação

Após a criação, o ArgoCD iniciará o processo de sincronização automaticamente.

1.  Observe o status da aplicação no dashboard. O objetivo é aguardar até que o status mude para **Healthy** e **Synced**.
2.  Para acompanhar a criação dos pods em tempo real, use o comando:
    ```bash
    kubectl get pods --watch
    ```

### Passo 6: Acesso à Aplicação Online Boutique

A aplicação está a rodar, mas o frontend não é exposto externamente por padrão.

1.  Abra um **novo terminal** e execute um `port-forward` para o serviço de frontend:
    ```bash
    kubectl port-forward svc/frontend-external 8090:80
    ```

2.  Acesse a loja no seu navegador através do endereço: `http://localhost:8090`.

### Passo 7: Limpeza do Ambiente (Opcional)

Para parar e remover os recursos criados:

1.  **Remover a Aplicação:** Na interface do ArgoCD, clique no botão **DELETE** no card da aplicação `online-boutique`.
2.  **Parar os Port-Forwards:** Vá aos terminais onde os comandos `port-forward` estão a ser executados e pressione `Ctrl + C`.
3.  **Desligar o Cluster:** No ícone do Rancher Desktop, selecione a opção "Shutdown" ou "Quit".
