# ☁️ Resumo Aula AZ-900 – Microsoft Azure Fundamentals  

Este documento reúne um **resumo prático** da aula de **AZ-900**, abordando dois pontos essenciais da plataforma **Microsoft Azure**:  
- 🚀 **Criação de Máquinas Virtuais (VMs)**  
- ⚡ **Criação de Aplicações Serverless (Azure Functions)**  

---

## 📌 1. Máquinas Virtuais (VMs)  

As **VMs no Azure** permitem emular servidores completos em nuvem.  

### 🔹 Passos principais para criar uma VM  
1. Acesse o **Portal do Azure**.  
2. Clique em **Criar um recurso > Máquina Virtual**.  
3. Configure:  
   - **Nome da VM**  
   - **Região** (ex.: Brazil South)  
   - **Sistema Operacional** (Windows/Linux)  
   - **Tamanho** (CPU/RAM – ex.: B1s, D2s_v3)  
4. Configure **Rede Virtual (VNet)** e **Grupo de Segurança** (firewall).  
5. Valide e clique em **Criar**.  

### ✅ Benefícios  
- Escalabilidade sob demanda.  
- Pagamento por uso (IaaS).  
- Suporte a diferentes SOs.  

---

## 📌 2. Azure Functions (Funções)  

O **Azure Functions** é um recurso **serverless** que permite rodar código sem precisar gerenciar servidores.  

### 🔹 Como criar uma Function App  
1. No **Portal do Azure**, clique em **Criar um recurso > Function App**.  
2. Configure:  
   - **Nome do App**  
   - **Região**  
   - **Sistema de hospedagem** (ex.: Consumption Plan).  
   - **Linguagem de programação** (C#, Python, JavaScript, etc.).  
3. Após a criação, adicione uma **Function** dentro do App.  
4. Defina o **gatilho** (ex.: HTTP Trigger, Timer, Blob Storage).  

### ✅ Benefícios  
- Paga apenas quando o código é executado.  
- Escalabilidade automática.  
- Integração nativa com outros serviços do Azure.  

---

## 🎯 Conclusão  

- O **Azure** fornece tanto **infraestrutura gerenciada (VMs)** quanto **recursos serverless (Functions)**.  
- Saber escolher a solução ideal faz parte do aprendizado do **AZ-900**.  
- VMs = controle total do servidor.  
- Functions = foco apenas no código, sem preocupar com servidores.  

---

## 📚 Recursos de Estudo  

- [📖 Documentação Oficial do Azure](https://learn.microsoft.com/azure)  
- [🎓 Microsoft Learn – AZ-900](https://learn.microsoft.com/certifications/exams/az-900)  
- [☁️ Portal do Azure](https://portal.azure.com/)  
