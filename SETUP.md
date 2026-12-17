# BOLEIROS BARBER — instalação e primeiro acesso

## Estrutura
- Aplicação web estática em `index.html`, publicada pelo GitHub Pages.
- Banco Supabase independente: projeto `ijirmckjzoeroyqcrgea`.
- O frontend usa somente a chave pública (publishable). Nenhuma chave secreta/service-role deve ser colocada no GitHub.
- RLS está ativada nas 11 tabelas. O banco começa fechado: nenhum usuário consegue entrar sem um perfil ativo.

## Ativar o GitHub Pages
1. Abra Settings do repositório.
2. Entre em Pages.
3. Em Build and deployment, escolha Deploy from a branch.
4. Selecione `main` e a pasta `/ (root)), salve.
5. Aguarde a publicação e use o endereço mostrado na tela Pages.

## Criar o primeiro acesso (Deniel)
1. No Supabase, abra Authentication → Users.
2. Adicione/invite o usuário de Deniel usando o e-mail correto.
3. Copie o UUID desse usuário.
4. Abra SQL Editor e execute, substituindo o UUID pelo valor copiado:

```sql
insert into public.profiles
  (id, full_name, role, active, can_view_financials, can_manage_financials)
values
  ('COLE-O-UUID-DO-DENIEL', 'Deniel', 'owner', true, true, true);
```

5. Deniel acessa o site com o e-mail e a senha criada no convite.

## Adicionar Iago
1. Deniel cria/convida Iago em Authentication → Users.
2. Copia o UUID de Iago.
3. No painel, entra em Profissionais → Vincular usuário e informa UUID, nome Iago, função Colaborador.
4. Deixe as permissões financeiras desativadas, a menos que Deniel decida autorizar. A autorização de visualização e a autorização de lançamentos são separadas.

## Regras de segurança aplicadas
- Deniel é proprietário e tem controle total.
- Colaboradores ativos podem operar a agenda interna.
- Financeiro exige autorização do proprietário.
- Catálogo de serviços e planos é alterado apenas pelo proprietário.
- Comissões só podem ser registradas pelo proprietário e o banco valida 60% profissional / 40% barbearia para profissionais ativos com perfil de barbeiro.
- Usuários não podem criar ou elevar o próprio perfil.
- A chave service-role nunca deve ser usada no frontend.

## Antes do uso real
- Definir e cadastrar horários de atendimento e durações dos serviços.
- Confirmar política de conflitos/sobreposição de horários.
- Testar login de Deniel e Iago e permissões de cada perfil.
- Configurar backups e revisar as opções de recuperação do plano Supabase.
- Conferir o endereço final do GitHub Pages em Settings → Pages.

## Observação
O sistema não promete disponibilidade absoluta. A hospedagem GitHub Pages e o Supabase são serviços externos; mantenha backups e faça testes de restauração periodicamente.
