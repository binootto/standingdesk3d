# Estação de Trabalho Industrial 3D (WebGL / Three.js + glTF 2.0)

Visualizador 3D interativo de estúdio com renderização fisicamente realista (**PBR — Physically Based Rendering**) e exportador integrado para **glTF 2.0 binário (`.glb`)** da **Estação de Trabalho Industrial**, desenvolvido em arquivo único (`single-file`) sem necessidade de etapas de build ou dependências locais.

---

## 📐 Especificações Técnicas e Dimensões Reais

O modelo 3D foi construído em escala real ($1\text{ unidade} = 1\text{ metro}$), centralizado nos eixos $X = 0$ e $Z = 0$, com a base dos pés apoiada exatamente em $Y = 0$:

| Característica | Medida / Detalhe |
| :--- | :--- |
| **Comprimento Total ($X$)** | $2,30\text{ m}$ |
| **Profundidade Total ($Z$)** | $0,60\text{ m}$ |
| **Altura Total ($Y$)** | $1,03\text{ m}$ |
| **Vão Livre Inferior (Pés)** | $0,125\text{ m}$ ($12,5\text{ cm}$) |
| **Espessura do Tampo** | $0,042\text{ m}$ ($4,2\text{ cm}$) com projeção perimetral de $1,4\text{ cm}$ |
| **Perfil Estrutural** | Metalon tubular quadrado $30 \times 30\text{ mm}$ chanfrado |

---

## 🏗️ Arquitetura Estrutural do Móvel

O grupo raiz exportável chamado `Estacao_de_Trabalho_Industrial` é organizado de forma hierárquica para facilitar a inspeção e edição em softwares externos (Blender, Unreal Engine, Unity, visualizadores CAD/Web):

1. **Tampo Superior (`Tampo_Madeira_Nobre`):**
   - Peça maciça em madeira nobre avermelhada/acastanhada (estilo Nogueira/Peroba) com bordas levemente chanfradas (`RoundedBoxGeometry`).
2. **Chassi Metálico (`Estrutura_Metal_Preto_Fosco`):**
   - Estrutura tubular em aço carbono preto fosco dividida em **2 níveis horizontais** e **3 colunas assimétricas**, sustentada por **6 pés** (4 nos cantos externos e 2 intermediários centrais de reforço).
3. **Laterais Híbridas (`Paineis_Laterais_e_Internos`):**
   - **Faixa Superior:** Painel fechado em madeira nobre encaixado na moldura metálica ao lado das gavetas.
   - **Faixa Inferior:** Chapa metálica preta fosca recuada internamente, dividida por **2 barras verticais ("em pé")** de metalon preto formando 3 vãos verticais em alto-relevo.
4. **Nível Superior — 3 Gavetas Largas (`Gavetas_Madeira`):**
   - Três gavetas alinhadas ocupando toda a largura superior, equipadas com caixaria interna completa e puxadores tubulares pretos foscos centralizados.
5. **Nível Inferior Esquerdo — Vitrine em Tela Expandida (`Portas_Tela_Metalica`):**
   - Duas portas de abrir com moldura em aço preto fosco, trinco superior central, puxadores verticais internos e preenchimento em **tela metálica expandida / grade losangular** com transparência (`alphaTest`), revelando a prateleira interna em madeira.
6. **Nível Inferior Central — 2 Gavetas Empilhadas:**
   - Duas gavetas menores empilhadas verticalmente na coluna central com o mesmo padrão de acabamento e puxadores tubulares.
7. **Nível Inferior Direito — Portas Estilo Contêiner (`Portas_Container_Vermelho`):**
   - Duas portas em chapa metálica corrugada (4 nervuras horizontais em alto-relevo) pintada de vermelho industrial acetinado (`#a8201a`).
   - Ferragens completas em aço galvanizado: **4 dobradiças externas** com parafusos aparentes, **2 barras verticais centrais de travamento** com guias/cames e **maçaneta/trava horizontal robusta**.

---

## 🎨 Texturas Procedurais PBR & Iluminação

Todas as texturas são geradas dinamicamente via **HTML5 Canvas (`1024x1024`)** com espaço de cor `SRGBColorSpace` para fidelidade cromática tanto no navegador quanto em visualizadores glTF externos:

- **Madeira Nobre Acetinada (`Madeira_Nobre_Acetinada`):** Geração procedural de tábuas longitudinais, veios orgânicos, nós naturais, porosidade e mapas de rugosidade (`roughnessMap`) e relevo tangente (`normalMap`).
- **Chapa Contêiner Vermelha (`Chapa_Container_Vermelho`):** Gradiente de corrugação horizontal combinado com microgranulação de pintura industrial e mapa normal de alta definição.
- **Tela Expandida Preta (`Tela_Expandida_Preta`):** Malha losangular gerada com canais de cor (`map`), recorte (`alphaMap`) e relevo metálico (`normalMap`).
- **Estúdio Virtual & Pós-Processamento:** Iluminação HDRI procedural (`PMREMGenerator`) com softboxes simulados, sombras suaves (`PCFSoftShadowMap`), mapeamento de tons cinematográfico (`ACESFilmicToneMapping`) e *Bloom* sutil (`UnrealBloomPass`).

---

## 🎮 Funcionalidades Interativas

- **Exportação Direta `.GLB` (`Baixar Modelo (.GLB)`):** Utiliza o `GLTFExporter` oficial do Three.js para gerar e baixar o arquivo binário `estacao-de-trabalho-industrial.glb` contendo exclusivamente a geometria, hierarquia, materiais e texturas do móvel (sem luzes, piso ou câmeras).
- **Animações Mecânicas:**
  - **Portas:** Abertura e fechamento articulado das 4 portas inferiores (tela expandida e contêiner vermelho).
  - **Gavetas (5):** Abertura deslizante escalonada das 3 gavetas superiores e das 2 gavetas centrais.
- **Ferramentas de Inspeção:**
  - **Cotas 3D:** Exibição/ocultação das linhas técnicas de dimensionamento ($2,30\text{ m} \times 0,60\text{ m} \times 1,03\text{ m}$).
  - **Raio-X (Wireframe):** Visualização da malha poligonal de todos os componentes.
- **Presets de Câmera:** Transições suaves entre as vistas *Isométrica*, *Frontal*, *Lateral*, *Superior* e *Detalhe Contêiner*.
- **100% Responsivo (Desktop & Mobile):** Interface adaptável com gestos nativos multi-touch (rotação com 1 dedo, zoom por pinça e pan com 2 dedos) e ajuste automático de FOV em telas retrato.

---

## 🚀 Como Executar Localmente ou Publicar

Como o projeto utiliza **ES Modules** e **Import Maps** apontando diretamente para o CDN oficial do `three@0.169.0`, não há necessidade de instalar pacotes via `npm`:

1. Salve o arquivo HTML (ex.: `index.html` ou `aparador_industrial_3d.html`).
2. Abra através de qualquer servidor HTTP local ou estático (como **GitHub Pages**, **VS Code Live Server**, **Vercel** ou `npx serve`).
   > *Nota:* Evite abrir via protocolo `file://` diretamente no navegador, pois políticas de segurança CORS bloqueiam módulos ES6 locais.

---

## 🛠️ Tecnologias Utilizadas

- **Three.js (`v0.169.0`)** — Motor WebGL 3D
- **OrbitControls** — Navegação orbital e gestos touch
- **RoundedBoxGeometry** — Geometrias chanfradas de precisão
- **GLTFExporter** — Serialização binária glTF 2.0 (`.glb`)
- **EffectComposer / UnrealBloomPass / OutputPass** — Pipeline de pós-processamento gráfico
- **HTML5 Canvas 2D API** — Síntese procedural de mapas Albedo, Normal, Roughness e Alpha