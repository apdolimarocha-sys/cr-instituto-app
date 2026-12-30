CR INSTITUTO — APP OFICIAL (CR X-TUDO) · PACOTE PWA v2.1
====================================================================
Status: PRÉVIA PARA VALIDAÇÃO DO CIDO (NÃO PUBLICAR SEM AUTORIZAÇÃO)

Endereço oficial de publicação (repositório separado; não sobrescrever o site institucional):
https://apdolimarocha-sys.github.io/cr-instituto-app/

Conteúdo do pacote:
- index.html               (App CR X-Tudo v2.1 com Simulador Clínico de RCP Integral)
- manifest.json            (Manifesto PWA standalone Android/iOS)
- sw.js                    (Service Worker isolado: prefixo cr-instituto-app-pwa-, cache v2.1)
- icons/icon-192.png       (Ícone 192x192)
- icons/icon-512.png       (Ícone 512x512)
- icons/icon-512-maskable.png (Ícone maskable Android 512x512)
- icons/apple-touch-icon.png  (Ícone iOS 180x180)

Novidades e correções consolidadas na v2.1:
1. Renomeado para Simulador Clínico de RCP (Integral), focado em toque/gestos, rapidez e imersão no Android (voz/texto opcionais e recolhidos).
2. Monitor compacto fixo no topo com relógio do cenário, cronômetro visível de ciclo 2:00 e controle explícito Iniciar / Pausar (não dispara relógio ao selecionar caso).
3. Nomes neutros de casos no modo Avaliação e monitor sem diagnóstico textual automático na avaliação (zero gabarito durante a cena; feedback no Debriefing).
4. Correção da transição de RCE (03:20): após o choque, retomar RCP imediatamente é recompensado sem penalização; RCE só se confirma na reavaliação de pulso após o ciclo.
5. Separação clínica entre DEA pré-hospitalar (sem IV/IO, fármacos ou energia manual) e Desfibrilador Manual / SAV.
6. Todas as correções da v1.1 preservadas (metrônomo 110 BPM / 545 ms por batida, cronômetro Date.now() sem deriva, cancelamento de carga pendente, Etapas 07, 12 e 13, SW isolado).
