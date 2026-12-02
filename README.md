# HTML2MP4

Converte um arquivo HTML em vídeo MP4 usando Chromium, Playwright e FFmpeg.

## Recursos
- Upload de HTML (máximo 5 MB)
- Duração de 5 a 60 segundos
- Resoluções 480p, 720p e 1080p
- 24, 30 ou 60 FPS
- Download automático do MP4
- Interface responsiva em preto e verde neon

## Executar com Docker
```bash
docker build -t html2mp4 .
docker run --rm -p 3000:3000 html2mp4
```
Acesse http://localhost:3000.

## Limitações e segurança
O site precisa de um servidor com Chromium e FFmpeg; GitHub Pages sozinho não executa a conversão. O HTML enviado é executado no navegador isolado do servidor, portanto envie somente arquivos confiáveis. Recursos externos precisam estar acessíveis ou incorporados no HTML. Configure autenticação, limites de uso e isolamento antes de disponibilizar publicamente.
