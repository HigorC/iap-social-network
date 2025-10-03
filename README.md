
# Projeto IAP – Central de Informações da Igreja  

> 📌 **Nota:** Este documento foi elaborado com base nas notas de uma **primeira reunião realizada hoje**.  
> Ele descreve a **ideia inicial do MVP** e pode ser expandido e ajustado conforme o projeto evolui.  

---

## 📖 Visão Geral  
O projeto tem como objetivo ser um **hub central de informações para a igreja**, reunindo conteúdos, comunicados e ferramentas de gestão em um único espaço digital.  

- **Usuários estimados:** ~700  
- **Plataformas:** Web + Mobile (com suporte a conteúdo offline)  

---

## 🔑 Sistema de Login e Permissões  

O sistema conta com **4 níveis de acesso (roles):**  
1. **Livre (visitante):** acesso sem login às publicações públicas.  
2. **Membro:** login pessoal atrelado à igreja local; acesso a boletins, aniversários, etc.  
3. **Igreja local (admin):** pode criar publicações, cadastrar boletins e gerenciar informações da sua igreja.  
4. **Diretoria:** acesso global entre igrejas; pode aprovar ou publicar conteúdos com alcance geral.  

**Possibilidades:**  
- Integração com **Google/Apple Login** para simplificar o acesso.  
- Definição de permissões flexíveis (conta única com diferentes roles ou múltiplas contas).  

---

## 📰 Publicações  

- **Locais:** criadas pela administração de cada igreja.  
- **Globais:** publicadas pela diretoria ou com aprovação dela.  
- **Automatizadas:** aniversariantes, eventos ou comunicados pré-agendados.  
- **Notificações Push:** alertas para novos conteúdos ou menções no boletim.  

---

## 📑 Boletins da Igreja  

- Cada igreja pode cadastrar seus boletins.  
- Visualização permitida para membros de outras igrejas.  
- Possibilidade de notificações automáticas para membros citados.  

---

## 🎉 Eventos  

- **Cadastro e gerenciamento de eventos** (igreja local ou global).  
- Campos ricos para filtros futuros: **tags, localização, pessoas envolvidas**.  
- Integração com publicações e calendário.  
- **Futuro:** inscrições, formulários, pagamentos e histórico de custos/eventos (ex.: gastos em retiros, cardápios, número de pessoas).  

---

## 🎂 Aniversariantes  

- Lista automática de aniversariantes do mês.  
- Possibilidade de publicações automáticas e lembretes.  

---

## 📋 Profissões  

- Cadastro de profissão no perfil de cada membro.  
- Objetivo: criar uma lista de serviços/profissionais dentro da igreja (ex.: chaveiro, barbeiro etc.).  

---

## 🌐 Tela Inicial / Estrutura de Navegação  

- **Feed inicial:** publicações locais e globais.  
- **Menus/Páginas:**  
  - Brado (conteúdo offline)  
  - Site oficial: [promessistas.org](https://promessistas.org/)  
  - Quem somos / Ministérios / Contatos oficiais  
  - TV Viva Promessa  
  - Rádio da Promessa  
  - Lives (ex.: culto de sexta-feira)  

---

## 📲 Funcionalidades Offline  

- Conteúdos que não precisam de internet devem continuar acessíveis:  
  - Brado  
  - Menus e links estáticos  
  - Publicações já baixadas  

---

## 🚀 Futuras Funcionalidades  

- Inscrições em eventos.  
- Pagamentos e doações online.  
- Formulários de pesquisa e interação.  
- Controle de presença em eventos.  
- Histórico de retiros/eventos para reuso de informações.  

---

## ✅ Resumo  

O sistema busca:  
- Unificar informações da igreja em um único lugar.  
- Garantir comunicação clara entre diretoria, igrejas locais e membros.  
- Ser **escalável**, iniciando com ~700 usuários.  
- Evoluir gradualmente com recursos como inscrições, pagamentos e histórico de eventos.  
