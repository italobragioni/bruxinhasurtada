# Rotina diária @bruxinhasurtada

Agenda 20 Reels por dia na @bruxinhasurtada (Instagram, vidIQ platformAccountId `30102984625973386`),
em 2 lotes, um vídeo a cada 2 minutos (America/Sao_Paulo, -03:00):

- Lote 1: 11:00, 11:02, ..., 11:18 (10 vídeos)
- Lote 2: 16:00, 16:02, ..., 16:18 (10 vídeos)

Os 10 com mais visualizações vão no lote 1, os outros 10 no lote 2.

Perfis de origem (todos do Italo): `biscoitonoelito`, `dannttezueiro`, `geladonatv`, `oscarrisonho`, `risadinhatv_`.
Ordem: **os de mais visualizações primeiro** (`engagement.playCount` do Apify), entre os que ainda não foram postados.

Legenda padrão (exata):

```
#TVアニメ「BRUXINHASURTADA」
今回は「神に祝福された、エンターテイメント界の王、BRUXINHASURTADA」についてお届けします！！
```

## Passos

1. `add_repo` italobragioni/bruxinhasurtada (access push), clone `--depth 1` em `/home/claude/bruxinhasurtada`.
   `pip install --break-system-packages opencv-python-headless numpy` se faltar; ffmpeg precisa estar instalado.
2. Leia `fila.json`. Se já existir `agendados_AAAA_MM_DD` de hoje, pare (o dia já está agendado).
3. Confira a conta com `vidiq_social_account_list`: se a @bruxinhasurtada estiver com `canPublish` false, NÃO agende;
   gere o link com `vidiq_social_account_connect` (platformAccountId acima) e mande ao Italo pelo SendUserMessage,
   com o link em bloco de código e a dica: copiar e colar numa aba privada do Safari, entrar com a @bruxinhasurtada.
4. Busque Reels pelo Apify (token vem no prompt da tarefa, nunca grave no repositório):
   `POST https://api.apify.com/v2/acts/lance_api~instagram-reels-downloader-api/run-sync-get-dataset-items?timeout=380`
   (header `Authorization: Bearer <token>`) com
   `{"profiles":[...5 perfis...],"profileContentType":"reels","profileResultsLimit":15}`.
   Use só itens com `author.username` em um dos 5 perfis (o Apify às vezes devolve Reels de outras contas).
   Ignore vídeos com mais de 90 s ou menos de 6 s e shortcodes que já estão em `ja_postados`, `pulados_*` ou em
   qualquer `agendados_*`. Ordene por `engagement.playCount` (maior primeiro) e separe ~26 candidatos.
5. Para cada candidato: `vidiq_video_upload` com `url` = `media.videoUrl` (não conta no limite de 10 do Instagram)
   → baixe o `videoUrl` do GCS com curl (o sandbox não alcança o CDN do Instagram).
6. Confira 1 frame de cada original (contact sheet). PULE e grave em `pulados_cassino`: vídeos com jogo de cassino/slot/aposta
   (ex.: "Gates of Olympus", "PRÊMIO R$", roleta). Pule também conteúdo impróprio.
7. Edite: `./editar.sh entrada.mp4 videos/bruxinha_<shortcode>.mp4` (até 4 em paralelo).
   - As marcas d'água dos perfis do Italo são trocadas pelo @bruxinhasurtada no mesmo lugar (automático, `marca_*.png`).
     A @geladonatv tem 3 variações (`marca_geladonatv*.png`), sempre no mesmo canto inferior esquerdo.
     Se aparecer um @ de perfil do Italo sem referência (ex.: @dannttezueiro ainda não tem), recorte a marca de um frame
     (tons de cinza, na resolução original do Reel, 720x1280) e salve como `marca_<perfil>.png`. Se o log não mostrar
     nenhuma linha "marca ..." num vídeo que tem @ do Italo, crie uma nova variação e edite de novo.
   - Vídeos da @oscarrisonho têm legenda escrita → rode com `SEM_ESPELHO=1`. Qualquer vídeo com texto escrito, idem.
   - Se o recorte automático pegar o cabeçalho do template de origem ou cortar demais, use `CROP_FORCADO=crop=W:H:X:Y`.
   - Saída 3 (`PULAR`) = marca se mexe → `pulados_marca_de_terceiro`.
   - Confira 1 frame de cada vídeo editado: só o vídeo dentro da moldura, nada de cabeçalho do template antigo,
     @ trocado, texto não espelhado, capa no 1º frame.
8. Precisa de 20 aprovados (se faltar, busque mais Reels com `profileResultsLimit` maior; se mesmo assim faltar,
   agende os que tiver e avise). Commit `videos/` + `fila.json` e `git -c push.negotiate=true push origin main`.
9. Para cada um, na ordem de visualizações: `vidiq_video_upload` com
   `https://raw.githubusercontent.com/italobragioni/bruxinhasurtada/<sha>/videos/<arquivo>`
   → `vidiq_social_post_draft_create` (media = uploadId, text = legenda padrão, destino INSTAGRAM com publishAt
   `AAAA-MM-DDTHH:MM:00-03:00`) → `vidiq_social_post_publish` com postId e revision.
   O aviso de "pacing too_close" do vidIQ é esperado: o Italo escolheu 2 minutos de intervalo, mantenha os horários.
   Sem legendas/edições pagas do vidIQ.
10. Grave `agendados_AAAA_MM_DD` em `fila.json`, commit e push. Apague os `videos/*.mp4` com mais de 3 dias.
11. Mande ao Italo (SendUserMessage) um resumo curto: quantos agendados, quantos pulados e por quê.

Regras: gastar o mínimo (edição local com ffmpeg); trocar só os @ dos perfis do Italo (marca_*.png), nunca de terceiros;
nunca publicar vídeo de cassino/aposta.
