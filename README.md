# Lobby Ultimate — The World SMP

Pacote unificado com os três mundos de lobby independentes. É um único repositório/pacote para baixar, mas mantém três mundos separados e não mistura nenhum deles com o Survival.

## Conteúdo e estado

- Tipo: MULTI_WORLD
- Mundo configurado: `lobby + nether_lobby + end_lobby`
- Spawn de referência: `principal 0.5,76,18.5; nether 0.5,74,18.5; end 0.5,75,18.5`
- Construção: Inclui as arquiteturas Principal, Nether e End, cada uma no seu próprio mundo, com NPC cartógrafo de RTP.
- Interação central: NPC cartógrafo protegido; clique com o botão direito para abrir o menu RTP do The World SMPCore.

> Este repositório guarda a especificação e a configuração do lobby. O mundo Minecraft jogável é gerado pelo The World SMPCore no servidor e pode ser exportado como ZIP com `/theworld exportlobbies`. Não há um arquivo de mundo binário neste repositório ainda.

## Gerar no servidor

1. Instale o JAR compilado do The World SMPCore em `plugins/`.
2. Reinicie o servidor.
3. Como administrador, execute `/theworld gerarlobbies` para criar os mundos que ainda não existem.
4. Para gerar uma nova versão sem apagar os mundos antigos, faça backup e execute `/theworld regenerarlobbies`.
5. Use `/theworld setspawn ultimate` se quiser ajustar o ponto de chegada.

## Requisitos

- Paper 26.3
- Java 25
- The World SMPCore

Projeto The World SMP — mundos de lobby separados do Survival.


## Pacote único para hospedagem

Execute `/theworld exportlobbies` no The World SMPCore. O plugin gera `Lobby-Ultimate.zip` com as três pastas de mundo dentro do mesmo arquivo, mantendo `lobby`, `nether_lobby` e `end_lobby` independentes. Também gera um ZIP individual para cada mundo. O arquivo Ultimate facilita baixar um único pacote e extrair os três mundos no diretório de mundos do servidor.

## Identificação dos NPCs

O NPC de teleporte tem uma placa flutuante com o nome **The World SMP** e uma descrição da função (RTP). A placa usa TextDisplay com alcance de visualização ampliado, para continuar visível de mais longe. Clique com o botão direito no cartógrafo para abrir os destinos.
