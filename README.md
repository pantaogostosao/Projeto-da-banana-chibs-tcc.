# Projeto da banana-chibs

## Fluxo de Navegação e UX
Este projeto segue o padrão MVC para garantir que a interface (View) seja
independente da lógica (Controller).

### Menu Principal
* **Início:** Visão geral do sistema.
* **Login:** Tela de acesso ao sistema onde o usuário informa e-mail/usuário e senha para entrar.
* **Configurações:** Edição de perfil e preferências.

### Fluxo de Ação Principal
Para realizar a função [NOME DA FUNÇÃO], o usuário percorre:
1. **Tela de Login:** Autenticação segura.
2. **Página Inicial:** Clique no botão de ação rápida.
3. **Formulário de Entrada:** Preenchimento de dados validados.
4. **Feedback Visual:** Mensagem de sucesso ao finalizar.

### Acessibilidade e Otimização
* **Contraste:** Utilizamos uma paleta de cores com alto contraste para facilitar
a leitura.
* **Navegação:** Implementamos nomes intuitivos nos botões (ex: em vez de
"OK", usamos "Salvar Alterações").

### Status das Rotas
Quando o usuário clica no botão "Realizar Ação", o sistema envia a solicitação para o Controller. O Controller simula a validação da ação e retorna uma resposta indicando sucesso, mantendo ou redirecionando o fluxo da aplicação.

### Feedback ao Usuário
O sistema avisa o usuário exibindo uma mensagem na tela informando que a ação está sendo processada. Além disso, a cor do texto é alterada, proporcionando um feedback visual imediato.

### Dificuldades Técnicas
Tive dificuldade em entender como separar corretamente a lógica do JavaScript (comportamento) da estrutura HTML (interface), principalmente na comunicação entre a View e o Controller.