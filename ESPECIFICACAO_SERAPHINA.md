# PyQuest — Seraphina, Guardiã Celestial

## Brief de produção do modelo 3D

**Personagem:** Seraphina  
**Papel:** Daeva jogável — Guerreiro Celestial  
**Direção artística:** fantasia AAA cinematográfica, combinando proporções e expressividade de anime com materiais, iluminação, pele, cabelo e armadura realistas. Referências de qualidade: MMORPGs modernos de fantasia e jogos de mundo aberto de alto orçamento. Não reproduzir personagens ou ativos protegidos de jogos existentes.

### Aparência
- Mulher adulta, silhueta atlética e heroica, anatomia natural e proporções consistentes.
- Cabelos longos dourados, mechas separadas e movimento secundário.
- Rosto expressivo, olhos luminosos azul-celeste ou dourados.
- Armadura celestial dourada com placas sobrepostas, filigranas, gravuras e detalhes em marfim.
- Duas asas grandes de penas individuais, rigadas para abrir, fechar e bater.
- Espada longa dourada com gema central e emissivo controlado.
- Materiais PBR: base color, metallic, roughness, normal e emissive quando necessário.

### Requisitos técnicos do GLB
- Arquivo: `assets/seraphina.glb`
- Formato: glTF 2.0 binário (.glb), unidade em metros, personagem em pé, origem no centro dos pés.
- Orientação: frente do personagem voltada para +Z (ou documentar a orientação caso diferente).
- Rig humanoide completo: coluna, pescoço, cabeça, clavículas, braços, mãos, dedos, pernas e pés.
- Rig adicional: asas esquerda/direita, penas principais e secundárias, cabelo e acessórios flexíveis.
- Malha otimizada para WebGL; LOD recomendado; texturas PBR em 2K (4K apenas se necessário).
- Meta inicial: 60–100 mil triângulos para personagem e acessórios, com transparências limitadas.
- Incluir animações nomeadas: `Idle`, `Walk`, `Run`, `Attack`, `Victory`, `Wing_Flap`, `Wing_Open`.
- A animação `Idle` deve ser a primeira ou estar claramente nomeada para seleção automática.
- Aplicar transformações e validar normais, pesos, materiais e texturas antes da exportação.
- Preferir texturas embutidas no GLB para simplificar hospedagem.

### Entregáveis do artista 3D
1. `seraphina.glb` com malha, materiais, esqueleto e animações.
2. Uma imagem de prévia frontal e outra em 3/4.
3. Lista dos nomes dos clips de animação e orientação do modelo.
4. Confirmação de licença de uso comercial e redistribuição no site.

## Integração já preparada

O `index.html` desta pasta:
- Mantém o sistema atual de missões, XP, equipamentos, forja e progresso.
- Carrega Three.js r128, GLTFLoader e OrbitControls.
- Procura o arquivo em `assets/seraphina.glb`.
- Ajusta a escala e posiciona o modelo automaticamente pela caixa delimitadora.
- Reproduz `Idle` (ou a primeira animação disponível).
- Permite girar a câmera com mouse/toque e zoom com a roda.
- Mantém o personagem geométrico provisório se o GLB ainda não estiver instalado.

### Instalação
1. Coloque o modelo final em `pyquest_seraphina/assets/seraphina.glb`.
2. Publique a pasta mantendo a estrutura `index.html` + `assets/seraphina.glb`.
3. Execute por um servidor HTTP/HTTPS (por exemplo, GitHub Pages). Não abra o HTML por `file://`.
4. Verifique o console do navegador se o GLB ou as texturas não carregarem.

**Importante:** o arquivo GLB final ainda precisa ser produzido/exportado por uma ferramenta de modelagem 3D. O código de integração está preparado, mas não inventa nem substitui o modelo 3D.
