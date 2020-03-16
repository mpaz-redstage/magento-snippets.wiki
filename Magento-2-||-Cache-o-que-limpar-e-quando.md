Todas as opções aqui são levadas em consideração que o modo development está ativado.

## Layouts xml:  
`exemplo: app/code/Redstage/Cars/view/frontend/layout/redstage_fusca_fusca_index.xml   `

limpar config   
`magento c:f config`

Testei:
- Caso crie uma nova classe Block, e voce chame ela no layout xml, voce só precisa limpar o config mesmo `c:f config`, a classe block continuara funcionando sem precisar limpar cache.
- Caso voce crie um novo template de phtml templates/fusca/fusca.phtml, voce só precisa limpar o config mesmo `c:f config` também, assim como o block php.
- Caso crie uma nova variável no block php, no construtor, nao precisa limpar cache também

## Arquivos PHTML - templates/file.phtml (arquivos de template phtml):     
`Não precisa limpar cache`

## Ao criar um novo tema:
`Não precisa limpar cache`
