# Rotina da casa

App pessoal (PWA) para a rotina da casa do casal: tarefas por frequência (a cada N dias, com barra que vai do verde ao vermelho), cômodos, rotinas de manhã e noite e divisão das tarefas entre os dois.

- Site estático no GitHub Pages, sem build.
- Dados no Supabase (mesmo projeto e usuário do app Fluxo; tabela `rotina_registros`, migração em `agenda-demandas/supabase/migrations/20261218100000_rotina.sql`).
- `config.js` tem só a URL e a chave anon (pública); a proteção vem das regras RLS.
