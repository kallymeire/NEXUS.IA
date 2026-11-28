# Relatorio Tecnico - Training Lab

## 1. Objetivo
Descrever o escopo e a finalidade do modulo `training-lab` no projeto NEXUS.IA.

## 2. Configuracao e Metodologia
- Ambiente, datasets, parametros e criterios de avaliacao utilizados.

## 3. Resultados e Metricas
- Consolidar metricas reais obtidas (sem valores simulados).

## 4. Limitacoes e Proximos Passos
- Registrar gargalos observados e melhorias planeadas.

## Dados extraidos do repositorio

### Resumo de `metrics.json`
```json
{"ml": [{"n": "MLP", "loss": [1.0565, 0.9854, 0.9324, 0.862, 0.8165, 0.762, 0.7082, 0.6728, 0.622, 0.5913, 0.548, 0.5148, 0.4902, 0.4691, 0.4278, 0.4044, 0.3888, 0.3732, 0.3452, 0.3224, 0.3161, 0.2809, 0.2816, 0.2557, 0.2393, 0.2261, 0.2182, 0.2174, 0.1945, 0.193, 0.1852, 0.1716, 0.1674, 0.1505, 0.1437, 0.1404, 0.1441, 0.1336, 0.1262, 0.1269], "val": [1.1001, 1.0244, 0.9862, 0.913, 0.8538, 0.8092, 0.754, 0.7291, 0.6739, 0.6299, 0.6074, 0.5483, 0.5327, 0.5218, 0.4624, 0.4491, 0.42, 0.4232, 0.3981, 0.3696, 0.3724, 0.3203, 0.3325, 0.3035, 0.2867, 0.2698, 0.2734, 0.2757, 0.2387, 0.2429, 0.217, 0.2226, 0.2168, 0.2103, 0.1984, 0.1789, 0.1857, 0.1837, 0.1569, 0.1708], "acc": [0.1199, 0.1805, 0.211, 0.2696, 0.317, 0.3526, 0.3968, 0.4167, 0.4609, 0.4961, 0.5141, 0.5614, 0.5738, 0.5826, 0.6301, 0.6407, 0.664, 0.6614, 0.6815, 0.7043, 0.7021, 0.7438, 0.734, 0.7572, 0.7706, 0.7842, 0.7813, 0.7794, 0.809, 0.8057, 0.8264, 0.8219, 0.8266, 0.8318, 0.8413, 0.8569, 0.8514, 0.853, 0.8745, 0.8634]}, {"n": "CNN", "loss": [0.9534, 0.8667, 0.788, 0.7321, 0.6559, 0.6008, 0.5517, 0.5144, 0.456, 0.4249, 0.3921, 0.3673, 0.3375, 0.3126, 0.2775, 0.2591, 0.2389, 0.2321, 0.2179, 0.1876, 0.1753, 0.1648, 0.1544, 0.1499, 0.1434, 0.1291, 0.1169, 0.1189, 0.1121, 0.1108, 0.1139, 0.1044, 0.097, 0.0955, 0.0936, 0.0783, 0.0926, 0.0879, 0.0876, 0.0842], "val": [0.9952, 0.9087, 0.8211, 0.7811, 0.6878, 0.6328, 0.588, 0.5493, 0.4962, 0.4565, 0.4221, 0.4018, 0.3705, 0.3535, 0.3083, 0.3153, 0.2873, 0.2666, 0.2555, 0.228, 
```

### Resumo de `avaliacao.json`
```json
{
  "projeto": "AgentFlow",
  "modelo": "gemini-3.1-flash-lite",
  "gerado_em": "2026-11-22T18:31:59+00:00",
  "total": 13,
  "passaram": 13,
  "erros": 0,
  "acertos_palavras": 13,
  "juiz": {
    "acertos": 13,
    "avaliados": 13
  },
  "divergencias": 0,
  "tokens": {
    "entrada": 7870,
    "saida": 959
  },
  "casos": [
    {
      "n": 1,
      "pergunta": "Qual o prazo para devolver um produto?",
      "agente_esperado": "loja",
      "agente": "loja",
      "palavras_ok": true,
      "juiz_ok": true,
      "passou": true,
      "erro": false,
      "tokens": 830,
      "motivo": "A resposta dada é mais completa e precisa que a esperada, mantendo a veracidade sobre o prazo de 7 dias para arrependimento e adicionando informações relevantes sobre defeitos."
    },
    {
      "n": 2,
      "pergunta": "Quanto tempo de garantia tem o monitor?",
      "agente_esperado": "loja",
      "agente": "loja",
      "palavras_ok": true,
      "juiz_ok": true,
      "passou": true,
      "erro": false,
      "tokens": 797,
      "motivo": "A resposta dada transmite a mesma informação essencial da resposta esperada, confirmando o prazo de 24 meses de garantia."
    },
    {
      "n": 3,
      "pergunta": "A partir de quanto o frete é grátis?",
      "agente_esperado": "loja",
      "agente": "loja",
      "palavras_ok": true,
      "juiz_ok": true,
      "passou": true,
      "erro": false,
      "tokens": 825,
      "motivo": "A resposta dada transmite a mesma informação essencia
```
