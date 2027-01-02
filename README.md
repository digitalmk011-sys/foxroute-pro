FoxRoute Pro V1.0 experimental. Publique todos os arquivos na raiz de um novo repositório GitHub Pages. Cadastro convencional adaptado da V1.9.5, separado das listas inteligentes. Scanner ZXing, XLSX e OCR dependem de bibliotecas CDN. Roteirização por vizinho mais próximo em linha reta, não por ruas. Para lotes grandes use coordenadas previamente fornecidas; consulta Nominatim interativa apenas para testes pequenos, sujeita a limites e confirmação. Não é versão comercial. Teste câmera, impressão, exportação e validação no celular. Não publique planilhas de clientes no GitHub.

V1.1: destino final persistente e melhoria 2-opt com extremos fixos.

V1.3.3: consulta ViaCEP opcional no cadastro inteligente e em cada item importado; seleção de rua, cidade, bairro e CEP. Número não validado pelo ViaCEP. Geolocalização separada.

V1.4.1: lista salva antes da otimização; revisão de candidatos aproximados sem digitar coordenadas. Pendências impedem numeração definitiva.

V1.4.3: geocodificação antecipada no cadastro, fila de consultas e reaproveitamento em sessão. Usa Nominatim existente para testes; produção requer provedor autorizado para volume.

V1.4.9: Geoapify via Worker central, sem chave no cliente; pontos inicial e final via Worker. Versão de teste: endpoint público ainda requer autenticação e limites antes de comercializar.

V1.4.9: validação geográfica antes de salvar novos pacotes no modo escanear e criar rota; botão de áudio persistente. Listas antigas/importadas podem exigir revisão.

V1.4.9: busca limitada de números vizinhos, confirmação aproximada, exportação XLSX independente, compartilhamento e abertura de URL configurável do RotaPro. Importação automática não implementada.

V1.5.0: busca progressiva até 32 números alternativos, referência de rua sem limite de diferença numérica, revisão filtrada após pesquisar toda a lista.

V1.5.2: normalização de coordenadas importadas, pesquisa de pendências em até três filas com orçamento global de 45 segundos, prévia de sequência quando restam pendências.

V1.5.3: download XLSX liberado após roteirização, com aviso de organização pendente e sem alterar a lista.

V1.5.4: comparação local de três percursos por distância em linha reta, com partida e destino fixos. Mesmo endereço e cidade em até 25 m recebem números individuais consecutivos.

V1.5.5: números ditados, consulta alternativa ao Photon, sugestão por ViaCEP e confirmação de referências aproximadas no cadastro inteligente. Teste com microfone e internet no celular.

V1.5.6: busca alternativa pelo nome da rua e seleção da referência mais próxima por numeração. Confira as linhas com status Aproximado na entrega.

V1.5.7: busca ampliada, confiança no Excel e na lista. Estimativa linear entre números da mesma paridade com intervalo de até 100 e distância de 5 a 150 m. Após otimizar, use Confirmar GPS na entrega na entrada do endereço. Precisão exigida de até 40 m. O ponto é salvo neste navegador e tem prioridade ao gerar novas rotas para o mesmo endereço, cidade e UF.

V1.5.8 — Integração com o RotaPro 3.31. Após finalizar a organização, o entregador pode enviar a lista com a sequência individual, os códigos e as coordenadas. As correções de GPS compatíveis ficam disponíveis para futuras rotas no mesmo navegador e aparelho.

V1.5.9 — O botão **Enviar ao RotaPro** abre diretamente o [RotaPro](https://digitalmk011-sys.github.io/rotapro2/), inclusive no primeiro envio. A lista do RotaPro deve estar vazia para receber as entregas.

V1.5.10 — Lotes parciais. Após a roteirização inicial, escaneie os pacotes ou confirme manualmente cada código digitado. Baixar Excel, compartilhar e enviar ao RotaPro pedem confirmação para recalcular apenas o lote. Sequence original identifica a etiqueta anterior. Após salvar ou transferir, use Iniciar outro lote para limpar a seleção. A lista completa continua disponível.

V1.5.11 — Cadastro por voz. Reconhecimento de datas por extenso, em algarismos e números romanos nos nomes de ruas. Tratamento de bairro e cidade após o número, escolha entre resultados ambíguos e mensagens de falha de consulta. Confira o texto antes de salvar. Dite rua, número, bairro e cidade. O complemento falado após a palavra apartamento, bloco ou complemento é descartado na busca e no endereço cadastrado.

V1.5.16 — Cadastro inteligente com consultas paralelas de CEP, Geoapify e Photon, interrupção de buscas de coordenadas ao editar o endereço e prazo de 8,5 s para a busca de coordenadas. Sugestão de grafia opcional em etapa separada.



V1.5.16 • Pesquisa Google de reserva pelo Worker foxroute-google. Configure o servidor separadamente.

V1.5.16 • Correção da grafia no cadastro manual e por voz. O original aparece na lista. Confira referências aproximadas e use Editar endereço antes de roteirizar. O GPS confirmado permanece separado.
V1.5.17 • Ruas por município e comparação fonética
Fonte dos nomes municipais: IBGE, CNEFE, Censo 2022. https://ftp.ibge.gov.br/Cadastro_Nacional_de_Enderecos_para_Fins_Estatisticos/Censo_Demografico_2022/Arquivos_CNEFE/CSV/Municipio/
Ao confirmar a cidade, confira a quantidade de referências. A primeira consulta depende de rede, suporte do navegador e arquivo municipal compatível (até 5 MB compactado e 32 MB descompactado). A lista de nomes é salva no navegador. Cadastros antigos e nomes divergentes podem exigir revisão. A busca online continua disponível se o arquivo falhar.
Teste com duas grafias semelhantes. Confira as sugestões na lista antes de roteirizar. O número deve permanecer igual. Uma sugestão de nome não valida a coordenada.

V1.5.18 • Localidades e referências do CNEFE 2022
Para ditar, informe rua, número, a palavra bairro, nome do bairro e cidade.
O bairro ordena as sugestões. Confira pela etiqueta. Os pontos do Censo são aproximados e exigem conferência no destino. O aplicativo considera número simples sem modificador, NV_GEO_COORD 1, coordenada válida e registro único no recorte consultado. O GPS confirmado tem prioridade.
Arquivos municipais grandes ou incompatíveis continuam com a pesquisa online. O cache de referências municipais é limitado. Para testar, confira a versão no cabeçalho e a contagem de logradouros. Compare uma entrega conhecida com GPS antes de usar em rota real.
