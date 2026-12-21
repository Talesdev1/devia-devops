# Diagnóstico

## Agente e modelo

Utilizei o OpenCode com o modelo Big Pickle (`opencode/big-pickle`).

## Trecho do log entregue ao agente

```text
    ============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/runner/work/devia-devops/devia-devops
configfile: pyproject.toml
testpaths: tests
collected 7 items

tests/test_descontos.py ....                                             [ 57%]
tests/test_relatorio.py .F.                                              [100%]

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
E         
E         Left contains 1 more item:
E         {'2026-03-02': 4990}
E         Right contains 1 more item:
E         {'2026-03-01': 4990}
E         
E         Full diff: (-: missing in left side, +: extra in left side)
E           {
E         -     '2026-03-01': 4990,
E         ?               ^
E         +     '2026-03-02': 4990,
E         ?               ^
E           }

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
  
  Left contains 1 more item:
  {'2026-03-02': 4990}
  Right contains 1 more item:
  {'2026-03-01': 4990}
  
  Full diff: (-: missing in left side, +: extra in left side)
    {
  -     '2026-03-01': 4990,
  ?               ^
  +     '2026-03-02': 4990,
  ?               ^
    }
========================= 1 failed, 6 passed in 0.03s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente

O teste `test_pedido_feito_a_noite_conta_no_dia_da_loja`, em `tests/test_relatorio.py`, falhou porque o relatório registrou uma venda de R$ 49,90 no dia 02/03/2026, quando deveria registrá-la no dia 01/03/2026.

O agente identificou o problema na função `data_do_pedido`, do arquivo `loja/relatorio.py`. Ela utilizava `datetime.fromtimestamp(criado_em)` sem especificar o fuso horário. Por padrão, essa função utiliza o fuso da máquina em que o código é executado.

Na minha máquina, o fuso é UTC-3. Por isso, o pedido era registrado corretamente às 22h30 do dia 1º de março. No GitHub Actions, que estava em UTC, o mesmo pedido correspondia a 01h30 do dia 2 de março.

O README informa que o fechamento do caixa deve seguir o horário de Campina Grande. A proposta do agente foi especificar esse fuso diretamente no código usando `ZoneInfo("America/Fortaleza")`.

## A causa estava certa?

Sim. Para confirmar o diagnóstico, o agente verificou o fuso horário da minha máquina com `date '+%Z %z'`, que retornou `-03 -0300`. Também comparou a conversão do timestamp `1772415000`, utilizado no teste, em diferentes fusos horários.

Em UTC, a data resultante era 02/03/2026. No fuso de Campina Grande, era 01/03/2026. Isso explicou por que os testes haviam passado localmente e falhado no GitHub Actions. O agente não repetiu a suíte antes de alterar o código, mas conseguiu reproduzir a diferença de datas.

Após a correção, o agente executou os testes em diferentes fusos horários e obteve os seguintes resultados.

| Comando | Resultado |
| --- | --- |
| `pytest -q` | 7 passed |
| `TZ=UTC pytest -q` | 7 passed |
| `TZ=America/Sao_Paulo pytest -q` | 7 passed |
| `TZ=Asia/Tokyo pytest -q` | 7 passed |

O agente também executou o comando abaixo em UTC e obteve a data esperada, `2026-03-01`.

```bash
TZ=UTC python -c "from loja.relatorio import data_do_pedido; print(data_do_pedido(1772415000))"
```

O comando `ruff check .` também passou sem apontar problemas.

## Correção aplicada

O agente explicou a causa do problema antes de alterar o código. Aceitei a primeira proposta porque ela seguia a regra de negócio da loja e resolvia a dependência do fuso horário da máquina. A alteração foi feita apenas em `loja/relatorio.py`. Os testes e a configuração do pipeline foram mantidos.

Foi utilizada a biblioteca padrão `zoneinfo` para definir o fuso da loja como `America/Fortaleza`. Em seguida, esse fuso foi passado como argumento para `datetime.fromtimestamp`.

```diff
diff --git a/loja/relatorio.py b/loja/relatorio.py
index b22ec22..21bd560 100644
--- a/loja/relatorio.py
+++ b/loja/relatorio.py
@@ -1,18 +1,21 @@
 """Relatórios de vendas da loja."""
 
 from collections import defaultdict
 from datetime import datetime
+from zoneinfo import ZoneInfo
+
+FUSO_LOJA = ZoneInfo("America/Fortaleza")
 
 
 def data_do_pedido(criado_em: int) -> str:
     """Devolve a data (AAAA-MM-DD) em que o pedido entra no relatório.
 
     `criado_em` é o instante do pedido em segundos desde a época Unix,
     como gravado pelo sistema de pagamentos.
     """
-    return datetime.fromtimestamp(criado_em).date().isoformat()
+    return datetime.fromtimestamp(criado_em, tz=FUSO_LOJA).date().isoformat()
 
 
 def vendas_por_dia(pedidos: list[dict]) -> dict[str, int]:
     """Soma o valor dos pedidos (em centavos) por dia, em ordem de data."""
     totais: dict[str, int] = defaultdict(int)
```

Com essa alteração, a data de cada pedido é calculada de acordo com o horário da loja, independentemente do fuso configurado na máquina. Não precisei alterar os testes nem configurar o fuso horário do runner para que eles passassem.
