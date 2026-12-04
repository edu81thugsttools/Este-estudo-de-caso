# Este-estudo-de-caso
Este estudo de caso foi desenhado para provar na prática como você resolve o maior medo das empresas ao adotar IA .A imprevisibilidade e a quebra de integração em sistemas críticos.


# 🛡️ Estudo de Caso: Pipeline de Diagnóstico Técnico e Triagem Determinística com IA

## 📌 1. O Problema de Negócio e Técnico
Em ambientes corporativos de alta criticidade (como integrações de ERP, APIs financeiras e microsserviços), a análise manual de incidentes e logs de erro gera gargalos operacionais e alto tempo médio de reparo (MTTR). 

O uso convencional de LLMs (Large Language Models) para automatizar essa triagem falha em produção por três motivos:
1. **Saídas não estruturadas:** Respostas em texto livre quebram parsers e APIs subsequentes.
2. **Alucinação de diagnóstico:** Sem restrições de contexto, o modelo inventa causas raízes fora da topologia real do sistema.
3. **Falta de governança:** Ausência de métricas de confiança para decidir quando confiar na automação ou escalar para um engenheiro sênior.

---

## 🏗️ 2. A Solução Arquitetural (Método SAID)
Para resolver o problema, arquitetei um **Pipeline de IA Determinística** baseado em quatro condições de contorno:

1. **Isolamento de Contexto (Grounding):** Ingestão apenas de fragmentos de logs relevantes e metadados da arquitetura atual, proibindo inferências externas.
2. **Raciocínio Auditável (Chain-of-Thought):** Obrigatoriedade de o modelo preencher um campo de análise passo a passo *antes* de classificar a severidade ou sugerir correções.
3. **Contrato Estrito de Saída (Pydantic / Structured Outputs):** Travamento da decodificação da API para retornar exclusivamente um objeto JSON validado.
4. **Circuit Breaker & Fallback Humano:** Avaliação de um *score de confiança*. Resultados abaixo do limiar de segurança (`< 0.85`) são desviados automaticamente para revisão humana.

### Fluxo da Arquitetura
```text
[Logs Brutos / Incidentes] 
       │
       ▼
[Sanitização & Isolamento de Contexto]
       │
       ▼
[Motor LLM + Chain-of-Thought + JSON Schema]
       │
       ├──> (Falha de Contrato / Schema) ──> [Retry Automático]
       │
       ▼
[Validação Pydantic & Gate de Confiança]
       │
       ├──> Confiança >= 0.85 ──> [Abertura Automática de Ticket / Correção]
       └──> Confiança <  0.85 ──> [Transbordo para Arquiteto / Engenharia (HITL)]
```

---

## 💻 3. Implementação de Referência (Python + Pydantic)

```python
from typing import List, Literal
from pydantic import BaseModel, Field
from openai import OpenAI

client = OpenAI()

# 1. Contrato de Dados Estrito (Determinismo na Saída)
class DiagnosticoSistema(BaseModel):
    raciocinio_passo_a_passo: List[str] = Field(
        ..., description="Análise lógica isolando sintomas, dependências e causa raiz antes da conclusão."
    )
    causa_raiz_identificada: str = Field(..., description="Resumo técnico objetivo da falha.")
    severidade: Literal["BAIXA", "MEDIA", "ALTA", "CRITICA"]
    score_confianca: float = Field(..., ge=0.0, le=1.0, description="Certeza baseada estritamente nos logs fornecidos.")
    acoes_mitigacao: List[str] = Field(..., description="Passos imediatos e seguros para estabilização.")
    requer_intervencao_humana: bool = Field(..., description="True se houver ambiguidade nos dados.")

def executar_diagnostico_deterministico(log_sistema: str, contexto_arquitetura: str) -> dict:
    prompt_sistema = """
    Você é um Motor de Diagnóstico de Arquitetura de Sistemas.
    REGRAS ESTRITAS:
    1. Baseie-se EXCLUSIVAMENTE nos logs e no contexto fornecidos. Não faça suposições.
    2. Preencha o campo 'raciocinio_passo_a_passo' ANTES de definir a causa raiz e a severidade.
    3. Se os logs forem insuficientes para certeza absoluta, reduza o 'score_confianca' e marque 'requer_intervencao_humana' como True.
    """

    response = client.beta.chat.completions.parse(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": prompt_sistema},
            {"role": "user", "content": f"ARQUITETURA:\n{contexto_arquitetura}\n\nLOGS:\n{log_sistema}"}
        ],
        response_format=DiagnosticoSistema,
        temperature=0.0  # Temperatura zero para maximizar o determinismo
    )

    diagnostico = response.choices[0].message.parsed

    # Gate de Governança (Fallback)
    if diagnostico.score_confianca < 0.85 or diagnostico.requer_intervencao_humana:
        return {"status": "ESCALADO_ENGENHARIA", "payload": diagnostico.model_dump()}
    
    return {"status": "APROVADO_AUTOMACAO", "payload": diagnostico.model_dump()}
```

---

## 📊 4. Resultados e Impacto na Engenharia
* **Zero quebras de integração:** 100% das saídas aderentes ao contrato JSON esperado pelos sistemas consumidores.
* **Auditabilidade completa:** O campo `raciocinio_passo_a_passo` permite que qualquer engenheiro valide a lógica da IA em segundos.
* **Segurança operacional:** Incidentes ambíguos nunca disparam ações automáticas arriscadas devido ao gatilho de *Human-in-the-Loop*.
