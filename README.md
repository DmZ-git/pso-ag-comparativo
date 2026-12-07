# Comparação de PSO e algoritmo genético para cinemática inversa

Estudo computacional de três estratégias de otimização aplicadas à cinemática inversa de um robô educacional BIMO de 6 graus de liberdade: Particle Swarm Optimization (PSO), algoritmo genético (AG) e PSO com Dynamic Fitness Landscape (PSO-DFL).

## O que é comparado

O projeto executa múltiplas repetições e analisa:

- erro de posição e convergência;
- diversidade da população;
- suavidade da trajetória e variação articular;
- tempo de execução;
- inicialização fria e *warm start*;
- testes estatísticos e visualizações dos resultados.

Os scripts salvam dados e gráficos para inspeção posterior. Os parâmetros e a trajetória de referência estão definidos nos arquivos de configuração e análise.

## Executar

Requer Python e as dependências do projeto.

```bash
pip install -r requirements.txt
python test_integrated_analysis.py
```

A execução padrão pode levar vários minutos. Ajuste o número de repetições e iterações apenas quando estiver fazendo testes exploratórios; registre a configuração usada ao comparar resultados.

## Contexto de aplicação

A cinemática inversa é necessária quando se quer que um braço robótico alcance uma posição desejada. Comparar métodos de otimização ajuda a estudar compromissos entre precisão, tempo de cálculo e suavidade de movimento. Os resultados deste repositório se aplicam ao robô, à trajetória e às configurações avaliadas; não estabelecem um vencedor universal.

## Tecnologias

Python · NumPy · SciPy · otimização metaheurística · análise estatística · visualização
