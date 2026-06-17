# ArquiteturaIII

# Resenha de Artigo Científico: Computação Neuromórfica

**Disciplina:** Arquitetura de Computadores  
**Tema:** Computação Neuromórfica  

---

## 1. Identificação do Artigo

*   **Título do artigo:** Neuromorphic Computing in the Era of Large Models
*   **Autores:** Y. Wang, Z. Zhang, L. Song, et al.
*   **Veículo de publicação:** IEEE (Institute of Electrical and Electronics Engineers)
*   **Ano de publicação:** 2024
*   **DOI ou URL:** [https://ieeexplore.ieee.org/document/10977800](https://ieeexplore.ieee.org/document/10977800)

---

## 2. Contextualização

A evolução da Inteligência Artificial (IA) tem sido marcada pelo surgimento de modelos de linguagem de larga escala (LLMs), como o Llama e o GPT. Embora esses modelos apresentem desempenho excepcional em diversas tarefas, sua implementação exige recursos computacionais massivos, resultando em um consumo energético alarmante. Por exemplo, o treinamento de modelos como o Llama 2 consome milhões de horas de GPU e gera centenas de toneladas de emissões de carbono. Mesmo na fase de inferência, o custo energético para processar respostas individuais em servidores convencionais é significativo.

Nesse cenário, a Computação Neuromórfica surge como uma alternativa fundamental para a área de Arquitetura de Computadores. Ao contrário das arquiteturas tradicionais de von Neumann, que sofrem com o gargalo de transferência de dados entre memória e processador, os sistemas neuromórficos buscam mimetizar o funcionamento biológico do cérebro humano. A relevância desse tema reside na capacidade de oferecer processamento altamente paralelo, assíncrono e orientado a eventos, o que permite uma redução drástica no consumo de energia, tornando viável a execução de modelos complexos em dispositivos de borda (*edge computing*) e sistemas com restrição de recursos.

---

## 3. Resumo do Trabalho

O artigo selecionado apresenta um levantamento abrangente sobre o potencial da computação neuromórfica para atender às demandas da era dos grandes modelos de IA. Os autores estruturam o trabalho em três pilares principais: arquiteturas de modelo, métodos de aprendizado e suporte em nível de hardware.

### 3.1 Motivação do trabalho
A principal motivação reside na insustentabilidade energética das arquiteturas computacionais atuais frente ao crescimento exponencial dos modelos de IA. Os autores destacam que, enquanto os sistemas convencionais (GPUs e TPUs) são otimizados para operações contínuas e síncronas, o cérebro humano opera com uma fração da energia, utilizando disparos discretos e processamento local. Assim, o trabalho busca caminhos para integrar a eficiência biológica com o poder dos modelos modernos.

### 3.2 Objetivos
O objetivo central é explorar como a computação neuromórfica pode endereçar os desafios de velocidade e eficiência energética para IAs de larga escala. O estudo visa identificar os avanços recentes, os desafios técnicos na conversão de redes neurais profundas (DNNs) para modelos baseados em picos (*spikes*), e as soluções de hardware que facilitam essa transição.

### 3.3 Metodologia utilizada
A metodologia consiste em uma revisão sistemática e análise técnica de trabalhos recentes na área. Os autores analisam o estado da arte em Redes Neurais de Spikes (SNNs), técnicas de conversão de ANN para SNN (ANN2SNN), e avaliam o desempenho de hardwares neuromórficos específicos, como o NorthPole da IBM e o Loihi da Intel, comparando-os com GPUs tradicionais como a NVIDIA H100.

### 3.4 Arquitetura proposta ou estudada
O estudo foca em duas frentes principais de arquitetura:
1.  **Spiking Neural Networks (SNNs):** Consideradas a terceira geração de redes neurais, utilizam disparos discretos no domínio temporal para codificar informação, permitindo computação orientada a eventos (*event-driven*).
2.  **Hardware Baseado em Memristores:** Dispositivos que combinam memória e processamento (*Processing-in-Memory*), eliminando a necessidade de movimentação constante de dados e reduzindo o consumo energético.

### 3.5 Principais contribuições
As contribuições do artigo incluem a demonstração de que o hardware neuromórfico pode entregar melhorias de eficiência energética entre 3x e 100x em comparação com GPUs convencionais. Além disso, o trabalho fornece um roteiro para a adaptação de mecanismos de atenção (transformers) para o paradigma de *spikes* e discute a importância da plasticidade sináptica para o aprendizado em tempo real diretamente no chip (*on-chip learning*).
