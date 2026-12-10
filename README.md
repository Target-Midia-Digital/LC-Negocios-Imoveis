# LC Negócios Imobiliários: site de imóveis

Site estático (só HTML), feito para as campanhas de Meta Ads da LC Negócios. Os leads do formulário vão para o C2S.

## Estrutura
- `index.html`: **home**, a vitrine com todos os imóveis. Cada card leva para a LP do imóvel.
- `<código>-<nome>/index.html`: **LP de cada imóvel** (uma pasta por imóvel)
  - `149762-casa-forquilhas/`: Casa Forquilhas, São José/SC
  - `149783-apto-barra-do-aririu/`: Apto Barra do Aririú, Palhoça/SC
  - `149296-casa-nova-palhoca/`: Casa Nova Palhoça, Palhoça/SC

As fotos e a logo carregam direto do site da LC, então não há outros arquivos.

## Publicação
- **Domínio único (mais simples):** publique a pasta inteira. Exemplo: `dominio.com.br/` abre a home e `dominio.com.br/149783-apto-barra-do-aririu/` abre a LP. Os links da home já apontam para as pastas.
- **Subdomínios:** aponte cada subdomínio para a pasta do imóvel (ex.: `149783.dominio.com.br` → `149783-apto-barra-do-aririu/`). Avise a Target qual é o domínio, para os links da home serem gerados com os subdomínios.

## Atualizações
Imóveis novos entram como pasta nova, e a home é atualizada com o card. Nenhum imóvel é removido sem pedido.
