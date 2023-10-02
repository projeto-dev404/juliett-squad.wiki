Este documento serve para registrar o padrão adotado para o projeto do nosso fluxo de git. 

O Gitflow é um modelo de fluxo de trabalho (workflow) para o controle de versão utilizando o Git, que é um sistema de controle de versão distribuído amplamente utilizado. 

Os principais ramos no Gitflow incluem:

![image](https://github.com/projeto-dev404/juliett-squad/assets/80720221/61eee7d4-f939-4628-801c-5a3995d2fda1)

Branch Principal (Master): Este ramo representa a versão de produção do software. Todas as versões estáveis e testadas são mescladas neste ramo. Normalmente, os commits diretos neste ramo são feitos apenas por meio de merges provenientes do ramo de desenvolvimento ou de versões específicas.

Branch de Desenvolvimento (Develop): Este é o ramo principal para a integração contínua. Novas funcionalidades e correções de bugs são desenvolvidas neste ramo. Sempre que uma funcionalidade está completa e pronta para ser testada, ela é mesclada de volta para o ramo de desenvolvimento.

Branches de Funcionalidade (Feature): Cada nova funcionalidade é desenvolvida em um ramo de funcionalidade separado. Esses ramos são criados a partir do ramo de desenvolvimento e, quando a funcionalidade está completa, são mesclados de volta para o ramo de desenvolvimento.

Branches de Lançamento (Release): Quando o desenvolvimento na ramificação de desenvolvimento atingiu um ponto em que uma nova versão pode ser lançada, um ramo de lançamento é criado. Isso permite que as correções finais sejam aplicadas antes da versão ser mesclada de volta para a ramificação de desenvolvimento e master.

Branch de Correção de Bugs (Hotfix): Se bugs críticos são detectados em produção, um ramo de hotfix é criado a partir do ramo master. Isso permite que correções sejam feitas rapidamente e mescladas de volta tanto para a master quanto para a branch de desenvolvimento.

O fluxo geral do Gitflow é:

Desenvolvimento contínuo ocorre no ramo de desenvolvimento.
Funcionalidades são desenvolvidas em ramos de funcionalidade separados.
Quando uma funcionalidade está pronta, ela é mesclada de volta para o ramo de desenvolvimento.
Periodicamente, um ramo de lançamento é criado para preparar uma nova versão.
Correções de bugs críticos podem ser feitas em ramos de hotfix.
Uma vez que uma versão está estável e pronta para ser lançada, ela é mesclada para o ramo master.
As atualizações no ramo master são então mescladas de volta para o ramo de desenvolvimento para garantir que ele também contenha todas as correções mais recentes.
O Gitflow fornece uma estrutura clara para o desenvolvimento de software colaborativo e é especialmente útil em projetos grandes e complexos, onde uma abordagem estruturada é crucial para garantir a estabilidade e a qualidade do software.