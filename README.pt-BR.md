# atakhrf1

**Plugin ATAK para Android que transforma um HackRF One em analisador de espectro, detector de drones/RF e localizador por RSSI, com saída no mapa do TAK em Cursor-on-Target (CoT).**

🇺🇸 [Read in English](README.md)

Celular e tablet · ATAK-CIV 5.6 e 5.7 · Somente recepção · Gratuito

![Telas do atakhrf1](images/layout-9-1.18-idioma-droneid.png)
*Mockup ilustrativo da v1.18 (valores inventados), não é captura do plugin rodando.*

## Download

Baixe o plugin assinado em **[Releases](../../releases)**. Escolha o APK da versão do seu ATAK (o plugin só carrega na versão do ATAK para a qual foi compilado):

| Seu ATAK-CIV | Download |
|---|---|
| **5.7** | [v1.18.3](../../releases/tag/v1.18.3) |
| **5.6** | [v1.18.2](../../releases/tag/v1.18.2) |

Versões anteriores: [v1.16.2 (ATAK 5.7)](../../releases/tag/v1.16.2) · [v1.16.1 (ATAK 5.6)](../../releases/tag/v1.16.1).

Os APKs são assinados pelo Third Party Pipeline do TAK.gov, então carregam no **ATAK-CIV da Play Store**. Desinstale antes qualquer versão compilada localmente (debug). O SHA-256 de cada arquivo está nas notas da release.

## O que faz

### Scan
- Espectro e waterfall ao vivo de um HackRF One por USB OTG.
- Categorias de interesse (Drones, Celular, Rádios, ISM) e presets de faixa, com modos de varredura por categoria.
- Banco de assinaturas de drones, varredura geral e por rajada, com as detecções destacadas.
- **Modo DroneID da DJI (I/Q)** (v1.18): recebe I/Q a 15,36 Msps e gira pelas frequências de DroneID em 2,4 e 5,8 GHz (13 de pesquisa pública, mais 3 extras na *varredura ampla*). Detecta a rajada (~0,64 ms), confere a estrutura OFDM (prefixo cíclico, 9 símbolos) e a sequência Zadoff-Chu. Cartão **âmbar** = "DroneID presente (não decodificado)"; **vermelho** = "confirmado". Gera CoT, entrada no Catálogo e alerta. **Gravar DroneID (I/Q)** salva 3 s a 15,36 Msps (~92 MB) para análise no PC (Inspectrum, GNU Radio).
- **Enlaces de vídeo digital de drone** (v1.17): classificados pela largura (DJI/Walksnail 25 e 50 Mbps, HDZero), pelo canal digital e pela continuidade, o que separa de Wi-Fi 5 GHz. Perfil próprio nas faixas 5,1 e 5,2/5,3 GHz. O vídeo em si não é decodificado nem mostrado.
- Ouvir FM/AM, inspecionar uma janela de 1 MHz e gravar 5 s de I/Q (`.cs8` + `.json`). As gravações nunca são apagadas automaticamente.

### Caça
- Localização por RSSI para enlaces de **frequência fixa**, com saída ao vivo no mapa do ATAK.
- A linha mostra só a direção e o círculo mostra a incerteza. Nenhum dos dois garante a posição da fonte.

### IA (opcional, só online)
- Uma segunda opinião sobre a detecção. Nunca é obrigatória, e o plugin funciona completo offline sem ela.
- Funciona com endpoints Anthropic e compatíveis com OpenAI.
- Veredictos cautelosos: nunca identifica uma pessoa nem um transmissor específico.

### Catálogo
- Catálogo persistente de frequências, com exportação CSV.
- Envie entradas ao mapa. O marcador não é a posição da fonte.

### Mapa e diagnóstico
- Identificadores CoT estáveis. Nenhuma posição é publicada sem fix de GPS.
- **Limpar** remove os itens do plugin do mapa do ATAK.
- Registros de diagnóstico periódicos.

### Idioma
- **Config. > Idioma / Language:** Automático (padrão), Português ou English. Vale na hora no painel inteiro, nos textos da análise, nos rótulos enviados como CoT e na resposta da IA.

## Limitações

- **Somente recepção.** O plugin nunca transmite.
- **O DroneID detecta só a presença.** Serial e posição do drone/piloto **ainda não são decodificados** (previsto para uma versão futura). Modelos novos, sem DroneID aberto, podem aparecer só como energia.
- Os enlaces de vídeo digital são classificados, não decodificados.
- A Caça funciona só para enlaces que ficam em uma frequência. Não acompanha salto de frequência.
- **Ainda sem teste em campo com drone real.** Testes automáticos de PC e a compilação contra o SDK do ATAK passam.
- Os resultados são indícios para o operador, não prova. Confirme sempre por outros meios.
- Confira as regras de monitoramento de rádio do seu país antes de usar.

## Requisitos

- ATAK-CIV 5.6 ou 5.7 no Android (celular ou tablet), HackRF One, USB OTG.

## Apoie o projeto

O plugin é gratuito. Se ele ajuda sua equipe, considere apoiar o trabalho:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/tiagoufbao)

Ou com doação via Pix (Brasil): `tiagoufba@gmail.com`

## Termos de uso

O plugin é distribuído gratuitamente, **somente em binário, no estado em que se encontra e sem garantia**. O código-fonte não é publicado. Você pode usá-lo e compartilhar o APK assinado sem alterações. Não modifique, revenda nem descompile. Você é responsável por usá-lo de acordo com as leis do seu país.

## Software de terceiros

- [libusb](https://libusb.info/), LGPL-2.1
- [libhackrf](https://github.com/greatscottgadgets/hackrf), BSD-3-Clause

## Sobre

Feito por Tiago (Salvador, Brasil). Projeto independente, sem vínculo com o TAK Product Center. ATAK e TAK são produtos do TAK Product Center.

