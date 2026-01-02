# Descrição para README.md

## 📋 Análise de Toxicidade: Influenciadores Neurodivergentes e o Discurso de Ódio no Instagram

### 🎯 Objetivo da Pesquisa
Esta pesquisa investiga o "Paradoxo da Visibilidade" - como a exposição digital, embora promotora de inclusão, pode intensificar vulnerabilidades para minorias neurodivergentes. O estudo compara quantitativamente e qualitativamente o discurso de ódio direcionado a influenciadores neurodivergentes versus neurotípicos no Instagram.

### 🔬 Metodologia
- **Corpus**: 2.000 comentários coletados dos perfis de Greta Thunberg (neurodivergente) e Thiago Ávila (neurotípico)
- **Período**: Após episódio de intercepção humanitária em 08 de junho de 2025
- **Técnica**: Análise de Sentimentos com modelo XLM-RoBERTa Large XNLI
- **Abordagem**: Classificação Zero-Shot (ZSC) multilíngue
- **Categorias analisadas**: 6 categorias de toxicidade + polaridade de sentimentos

### 📊 Resultados Principais

#### 📈 Análise de Polaridade
| Influenciador | Neurotipo | Comentários Negativos | Comentários Positivos |
|---------------|-----------|----------------------|----------------------|
| **Greta Thunberg** | Neurodivergente | **88,4%** | 11,6% |
| **Thiago Ávila** | Neurotípico | **73,4%** | 26,6% |

#### 🔥 Frequência de Categorias Negativas (score > 0,6)
| Categoria | Greta | Thiago | Diferença |
|-----------|-------|--------|-----------|
| Insulto Pessoal | **473** | 262 | +211 |
| Linguagem Obscena | **465** | 281 | +184 |
| Discurso de Ódio | **443** | 280 | +163 |
| Crítica Agressiva | **418** | 273 | +145 |
| Ameaça/Violência | **352** | 266 | +86 |
| **TOTAL** | **2.151** | **1.362** | **+789** |

### 📝 Conclusões
- **Assimetria significativa**: Greta (neurodivergente) recebeu **15% mais comentários negativos** que Thiago
- **Diferença qualitativa**: Ataques a Greta focam na **desumanização**; ataques a Thiago focam na **ideologia política**
- **Paradoxo da Visibilidade confirmado**: A neurodivergência atua como **catalisador de violência simbólica**
- **Demanda por políticas**: Necessidade de moderação de conteúdo sensível à diversidade neurocognitiva

### 🏗️ Estrutura do Repositório

```
analise-sentimentos-toxicidade/
├── README.md
├── requirements.txt
├── .gitignore
├── analise_sentimentos.py
└── data/
    └── Base_Greta.txt
    

### 🛠️ Como Usar
1. Clone o repositório
2. Instale dependências: `pip install -r requirements.txt`
3. Execute o script principal: `python src/analise_sentimentos.py`
4. Consulte os notebooks para análises específicas

Ou 

### 🛠️ Link para o Colab
 https://colab.research.google.com/drive/1pV9LAVvcfQSUKkHFtatw2SLVsSq6kNHS?usp=sharing

### 👥 Autores
1. **Rute Oliveira de Almeida** - UFAM - rute.almeida@ufam.edu.br
2. **Ana Cláudia de Araújo Moxotó** - UFAM - anaclaudiamoxoto@ufam.edu.br
3. **Edjard Mota** - IComp/UFAM - edjard@icomp.ufam.edu.br

### 📄 Licença
MIT License - veja o arquivo LICENSE para detalhes.

---

**Palavras-chave**: Neurodiversidade, Capacitismo Digital, Discurso de Ódio, Análise de Sentimentos, Paradoxo da Visibilidade, Instagram, Greta Thunberg, Thiago Ávila.
