FoxRoute Pro V1.0 experimental. Publique todos os arquivos na raiz de um novo repositório GitHub Pages. Cadastro convencional adaptado da V1.9.5, separado das listas inteligentes. Scanner ZXing, XLSX e OCR dependem de bibliotecas CDN. Roteirização por vizinho mais próximo em linha reta, não por ruas. Para lotes grandes use coordenadas previamente fornecidas; consulta Nominatim interativa apenas para testes pequenos, sujeita a limites e confirmação. Não é versão comercial. Teste câmera, impressão, exportação e validação no celular. Não publique planilhas de clientes no GitHub.

V1.1: destino final persistente e melhoria 2-opt com extremos fixos.

V1.3.3: consulta ViaCEP opcional no cadastro inteligente e em cada item importado; seleção de rua, cidade, bairro e CEP. Número não validado pelo ViaCEP. Geolocalização separada.

V1.4.1: lista salva antes da otimização; revisão de candidatos aproximados sem digitar coordenadas. Pendências impedem numeração definitiva.

V1.4.3: geocodificação antecipada no cadastro, fila de consultas e reaproveitamento em sessão. Usa Nominatim existente para testes; produção requer provedor autorizado para volume.

V1.4.7: Geoapify via Worker central, sem chave no cliente; pontos inicial e final via Worker. Versão de teste: endpoint público ainda requer autenticação e limites antes de comercializar.

V1.4.7: validação geográfica antes de salvar novos pacotes no modo escanear e criar rota; botão de áudio persistente. Listas antigas/importadas podem exigir revisão.

V1.4.7: busca limitada de números vizinhos, confirmação aproximada, exportação XLSX independente, compartilhamento e abertura de URL configurável do RotaPro. Importação automática não implementada.

V1.4.8: salvamento sem bloqueio geográfico; localização automática, rota parcial com agrupamento textual dos não localizados. Coordenadas aproximadas exportadas em colunas de referência, deixando Latitude/Longitude vazias para nova busca no app receptor. ViaCEP único automático.
