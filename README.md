# Análise de feedback bancário com IA

Exercício de engenharia de prompts para ajudar a equipe de experiência do cliente a priorizar melhorias no aplicativo e no atendimento de um banco fictício.

## Etapas do desafio

1. **Definir a intenção.** Identificar problemas recorrentes, elogios e oportunidades a partir de comentários sobre serviços digitais. O resultado deve apoiar a triagem pela equipe de experiência do cliente.
2. **Adicionar contexto e restrições.** Definir os campos da amostra e os critérios de tema, sentimento e urgência. Usar IDs como evidência, proteger dados sensíveis e limitar as conclusões aos comentários disponíveis.
3. **Unir e refinar.** Reunir papel, objetivo, critérios e formato no prompt final. Incluir regras para comentários mistos, contagens de temas e situações com evidência insuficiente.

## Como testar

Copie o [prompt final](prompt-final.md) e substitua o marcador `[COLE O CSV AQUI]` pelo conteúdo de [feedbacks-ficticios.csv](feedbacks-ficticios.csv). Envie o texto completo ao assistente de IA.

Ao conferir a resposta, procure oito IDs únicos na classificação. Acompanhe se os registros FB01 e FB03 foram associados à dificuldade de acompanhar o status do Pix, se FB04 recebeu sentimento misto e se FB05 recebeu urgência alta como relato de possível cobrança duplicada. A amostra é fictícia e serve para testar o prompt.
