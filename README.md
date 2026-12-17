# My Academic Planner 🎀 — Etapa 1

App web instalável (PWA) para acompanhar a graduação: notas, exame especial, frequência, agenda, atividades e lembretes.

## O que já funciona
- **Cadastros:** várias faculdades, cursos (Direito e Medicina Veterinária já vêm criados), semestres (com arquivamento) e disciplinas com professor, carga horária, modalidade, horários, sala, cor e link do portal.
- **Notas:** distribuição de pontos da Dom Helder (presencial e EAD) editável por disciplina, nota zero diferente de “não lançada”, soma automática, pontos disponíveis, quanto falta na próxima prova, modo simulação, histórico de alterações e barra até a média.
- **Exame especial:** detecção automática, nota necessária, 3 regras configuráveis por faculdade (substitui a menor nota elegível, vira nota final, ou média), data/horário/sala e simulação.
- **Situação por cores:** verde, rosa, amarelo, laranja, vermelho (risco × reprovação confirmada) e cinza — considerando também a frequência.
- **Frequência:** faltas com data e horas/aula, atestados e justificativas, % de frequência, faltas restantes, simulação “se eu faltar N aulas”, alertas e eventos obrigatórios separados.
- **Agenda:** dia, semana e mês; aulas geradas pelos horários (pulando feriados e recessos), provas, entregas, atividades online, exames, aulões, eventos e reuniões; exportação `.ics` para o calendário do celular, com alarmes de 7, 3, 1 dia e no dia.
- **Atividades:** descrição, pontos, prazo com horário, link, anexos (links), checklist, prioridade e os 7 status (“Atrasada” é automático).
- **Lembretes:** central de avisos, notificações do aparelho quando permitidas, antecedências e dia de conferir o portal configuráveis.
- **Painel inicial**, tema claro/escuro, cor de destaque, backup/restauração JSON, exportação de notas em CSV (abre no Excel).

## Como usar como app no iPhone
1. Publique a pasta em qualquer hospedagem estática com HTTPS (GitHub Pages, Netlify, Vercel).
2. Abra o endereço no Safari › Compartilhar › **Adicionar à Tela de Início**.
3. Funciona sem internet depois da primeira abertura (service worker).

## Limites desta etapa
- Sem servidor próprio: os dados ficam no aparelho (faça backup) — ou na sua conta Claude quando aberto pelo link do claude.ai, que sincroniza entre aparelhos.
- Notificações com o app **fechado** exigem um servidor de push (etapa 2). Até lá, use a exportação `.ics`: o calendário do celular dispara os alarmes.
- Upload de arquivos, IA e as áreas Estudos, Biblioteca, Horas complementares, OAB, TCC, Estágios e Histórico ficam para as próximas etapas (já estão no menu).
