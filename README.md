# Kodland Voice

Aplicação de linha de comando que grava a fala em português, converte o áudio em texto e traduz o resultado para o idioma escolhido.

## Como funciona

1. O programa solicita o idioma de destino.
2. Grava cinco segundos de áudio pelo microfone.
3. Reconhece a fala usando o Google Speech Recognition.
4. Exibe o texto reconhecido e sua tradução.
5. Volta a solicitar outro idioma e continua em execução.

## Requisitos

- Python 3.9 ou superior. Python usa `3.9`, e não `3.09`, para identificar essa versão.
- Microfone funcionando e permitido pelo sistema operacional
- Conexão com a internet
- Suporte ao PortAudio para o `sounddevice`. No Windows, ele normalmente já vem incluído na instalação do pacote; em outros sistemas, pode ser necessário instalá-lo separadamente.

## Instalação

Clone ou baixe este projeto e, no diretório do arquivo `main.py`, instale as dependências:

```bash
pip install sounddevice numpy scipy SpeechRecognition googletrans==4.0.0-rc1
```

No Windows, caso o `sounddevice` não encontre um dispositivo de áudio, verifique as permissões do microfone em **Configurações > Privacidade e segurança > Microfone**.

## Execução

```bash
python main.py
```

Quando o programa solicitar um idioma, informe um dos códigos disponíveis:

| Idioma | Código |
| --- | --- |
| Inglês | `en` |
| Espanhol | `es` |
| Russo | `ru` |
| Português | `pt` |
| Indonésio | `id` |
| Polonês | `pl` |
| Italiano | `it` |
| Turco | `tr` |

Depois de escolher o idioma, fale durante a gravação. O áudio é salvo temporariamente como `output.wav` e substituído na próxima gravação.

## Observações

- A fala é reconhecida como português do Brasil (`pt-BR`), independentemente do idioma de destino.
- Cada gravação dura cinco segundos.
- O reconhecimento e a tradução dependem de serviços online do Google.
- Para encerrar o programa, use `Ctrl+C` no terminal.
- Falhas de reconhecimento por silêncio ou ruído e erros de conexão do serviço de reconhecimento são informados no terminal. Falhas de gravação ou de tradução podem interromper o programa, pois não são tratadas pelo código atual.

## Licença

Este projeto não especifica uma licença atualmente.
