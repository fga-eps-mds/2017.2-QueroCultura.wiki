[[images/sprint-images/sprint7/metrics_sprint7.png]]

* A implementação do Cache na aplicação através do Redis + Celery impacta diretamente nas linhas de código python e na cobertura, devemos cuidar para manter os testes em níveis aceitáveis.

* A substituição do GPA por Manutenibilidade criou um problema para a qualidade do código, ela avalia muitos critérios de forma errada, jogando nossa avaliação muito abaixo do esperado para o antigo GPA 3,5. O principal problema detectado é duplicação de código, que realmente acontece em alguns pontos, porém, a ferramenta detecta inclusive "imports" como duplicação em arquivos diferentes, o tempo estimado pela ferramenta para correção dos débitos técnicos é de 4 mêses.

* A ferramenta landscape permanece sem novas análises de código, estagnada no valor da sprint 5.