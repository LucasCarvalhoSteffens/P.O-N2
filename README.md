# 📘 Questões de Programação Linear – Método Simplex

Este documento apresenta **duas questões independentes** de otimização linear, cada uma com **múltiplas variáveis de decisão**, idealizadas para serem resolvidas pelo **Método Simplex**.  
Os problemas abordam contextos reais de **gestão de produção**: uma montadora de carros e uma fábrica de computadores personalizados.

---

## 🚗 Questão 1 — Produção de Carros (Montadora)

### **Contexto**
Uma montadora fabrica quatro modelos de veículos e precisa planejar sua produção mensal para **maximizar o lucro total**, respeitando limitações de recursos como chassis, motores, mão de obra e orçamento.

### **Variáveis de decisão**
| Variável | Produto     | Descrição          |
|---------:|-------------|--------------------|
| x1 | Compacto  | Carro pequeno urbano |
| x2 | SUV       | Utilitário esportivo |
| x3 | Sedan     | Modelo médio de luxo |
| x4 | Esportivo | Carro de alto desempenho |

### **Tabela de lucro (por unidade)**
| Modelo   | Variável | Lucro (R$) |
|---------:|---------:|-----------:|
| Compacto | x1       | 25.000     |
| SUV      | x2       | 40.000     |
| Sedan    | x3       | 35.000     |
| Esportivo| x4       | 60.000     |

### **Recursos disponíveis (mensal)**
| Recurso         | Disponível |
|----------------:|-----------:|
| Chassis         | 250 unidades |
| Motores         | 220 unidades |
| Mão de obra     | 5.000 horas |
| Orçamento       | R$ 7.000.000 |

### **Peças / Consumo por unidade (recursos usados por modelo)**
| Recurso / Modelo | x1 (Compacto) | x2 (SUV) | x3 (Sedan) | x4 (Esportivo) |
|------------------:|--------------:|---------:|-----------:|---------------:|
| Chassis (unid.)   | 1             | 1        | 1          | 1              |
| Motores (unid.)   | 1             | 1        | 1          | 1              |
| Mão de obra (h)   | 20            | 40       | 30         | 50             |
| Custo produção (R$)| 80.000       | 150.000  | 120.000    | 200.000        |

### **Função Objetivo**
Maximizar o lucro total:
```
Z = 25.000 x1 + 40.000 x2 + 35.000 x3 + 60.000 x4
```

### **Restrições**
- Chassis disponíveis: `x1 + x2 + x3 + x4 ≤ 250`  
- Motores disponíveis: `x1 + x2 + x3 + x4 ≤ 220`  
- Mão de obra: `20x1 + 40x2 + 30x3 + 50x4 ≤ 5000`  
- Orçamento: `80.000x1 + 150.000x2 + 120.000x3 + 200.000x4 ≤ 7.000.000`  
- Produção mínima de SUVs: `x2 ≥ 30`  
- Limite de esportivos: `x4 ≤ 100`  
- Não negatividade: `x1, x2, x3, x4 ≥ 0`

---

## 💻 Questão 2 — Montagem de Computadores Personalizados

### **Contexto**
Uma empresa monta diferentes tipos de computadores personalizados e precisa planejar a produção semanal para **maximizar o lucro total**, respeitando limites de componentes, horas de montagem e orçamento.

### **Variáveis de decisão**
| Variável | Produto |
|---------:|---------|
| x1 | Desktop Básico |
| x2 | Desktop Gamer |
| x3 | Notebook |
| x4 | Workstation |
| x5 | Mini-PC |

### **Tabela de lucro (por unidade)**
| Modelo          | Variável | Lucro (R$) |
|----------------:|---------:|-----------:|
| Desktop Básico  | x1       | 800        |
| Desktop Gamer   | x2       | 1.500      |
| Notebook        | x3       | 1.200      |
| Workstation     | x4       | 2.500      |
| Mini-PC         | x5       | 700        |

### **Recursos disponíveis (semanal)**
| Recurso      | Disponível |
|-------------:|-----------:|
| Processadores (CPU) | 300 unidades |
| Memória RAM (kits)  | 400 kits |
| Placas de vídeo (GPU) | 120 unidades |
| SSDs            | 200 unidades |
| Horas de montagem| 2.000 horas |
| Orçamento        | R$ 700.000 |

### **Peças / Consumo por unidade (recursos usados por modelo)**
| Recurso / Modelo   | x1 (Desktop Básico) | x2 (Desktop Gamer) | x3 (Notebook) | x4 (Workstation) | x5 (Mini-PC) |
|--------------------:|--------------------:|-------------------:|--------------:|-----------------:|-------------:|
| CPU (unid.)         | 1                   | 1                  | 1             | 1                | 1            |
| RAM (kits)          | 2                   | 4                  | 2             | 8                | 1            |
| GPU (unid.)         | 0                   | 1                  | 0             | 1                | 0            |
| SSD (unid.)         | 0                   | 1                  | 1             | 1                | 0            |
| Montagem (h)        | 5                   | 10                 | 8             | 15               | 3            |
| Custo produção (R$) | 2.000               | 5.000              | 3.500         | 8.000            | 1.500        |

### **Função Objetivo**
Maximizar o lucro total:
```
Z = 800 x1 + 1.500 x2 + 1.200 x3 + 2.500 x4 + 700 x5
```

### **Restrições**
- CPUs: `x1 + x2 + x3 + x4 + x5 ≤ 300`  
- RAM kits: `2x1 + 4x2 + 2x3 + 8x4 + 1x5 ≤ 400`  
- GPUs: `x2 + x4 ≤ 120`  
- SSDs: `x2 + x3 + x4 ≤ 200`  
- Horas de montagem: `5x1 + 10x2 + 8x3 + 15x4 + 3x5 ≤ 2000`  
- Orçamento: `2000x1 + 5000x2 + 3500x3 + 8000x4 + 1500x5 ≤ 700000`  
- Produção mínima de Desktops Gamer: `x2 ≥ 40`  
- Produção mínima de Mini-PCs: `x5 ≥ 30`  
- Limite de Workstations: `x4 ≤ 50`  
- Não negatividade: `x1, x2, x3, x4, x5 ≥ 0`

---

**Autor:** Guilherme Machado e Lucas de Carvalho Steffens
**Data:** Outubro de 2025
