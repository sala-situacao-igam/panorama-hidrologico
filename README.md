# Panorama hidrológico (videowall)

Painel público da Sala de Situação (IGAM/SIMGE): nível atual de estações fluviométricas comparado com a faixa 15–85% da série telemétrica de dezembro.

- `index.html`: o painel. Os dados de referência vão embutidos na página. Os dados do mês são atualizados pelo app da web do Apps Script (`AO_VIVO.url`).
- Fonte dos dados ao vivo: ANA Hidro-Telemetria, coletada de hora em hora por um projeto próprio do Apps Script.

Segurança: a página não lê parâmetros da URL; a fonte é fixa no código; as bibliotecas externas têm SRI; uma política CSP limita de onde a página carrega scripts e dados.
