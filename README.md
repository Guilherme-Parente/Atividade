:::writing{variant=“standard” id=“84219”}

🛡️ Mini-SQAP — ShopFast (Black Friday Hardening)

📌 Contexto

Na última Black Friday, a plataforma ShopFast apresentou uma falha crítica ao permitir a aplicação de descontos sem validação do pagamento.

A origem do problema não foi apenas técnica, mas estrutural:
	•	Ausência de validação entre serviços
	•	Falta de governança no pipeline
	•	Decisões baseadas em suposição (“achismo”)

Impacto:
	•	Pedidos aprovados sem pagamento
	•	Prejuízo financeiro
	•	Falha logística em escala

⸻

🏛️ Política de Qualidade (Base IEEE 730)

🔒 Regra Imutável 01 — Consistência Financeira Obrigatória

Nenhum desconto pode ser aplicado sem confirmação de pagamento autorizado.

🔧 Enforcement (bloqueio automatizado)
O pipeline CI/CD bloqueia o deploy se:
	•	Não existir teste de integração validando:
	•	pagamento aprovado → desconto permitido
	•	pagamento recusado → desconto bloqueado
	•	Cobertura de testes no domínio financeiro < 85%
	•	Falha em testes de contrato entre serviços (Payment ↔ Order)

⸻

⚙️ Regra Imutável 02 — Isolamento de Regra Crítica + Fail Fast

Regras de preço, desconto e frete devem ser isoladas e validadas antes de qualquer processamento.

🔧 Enforcement (bloqueio automatizado)
O deploy é impedido se:
	•	A lógica estiver acoplada à camada de interface (Controller/UI)
	•	Não houver validação explícita antes da aplicação do desconto
	•	Exceções de negócio não forem lançadas corretamente (fail fast)

⸻

⚠️ Matriz de Risco (Probabilidade × Impacto)

Risco: Aplicação de desconto sem validação de pagamento
	•	Probabilidade: Alta
	•	Impacto: Muito Alto

Classificação: 🔴 Risco Extremo

A falha evidencia ausência de governança preventiva.
A estratégia proposta bloqueia versões inconsistentes ainda no pipeline.

⸻

📉 Impacto no DORA (Change Failure Rate)

A abordagem reduz falhas em produção ao:
	•	Antecipar validações no CI/CD (shift-left)
	•	Bloquear builds inconsistentes
	•	Eliminar decisões não validadas tecnicamente

Resultado esperado: redução do Change Failure Rate e aumento da confiabilidade.

⸻

🎯 Sumário Executivo

A falha da ShopFast foi causada por ausência de controle preventivo.

Este Mini-SQAP estabelece:
	•	Regras imutáveis com bloqueio automatizado
	•	Validação rigorosa no domínio financeiro
	•	Separação clara de responsabilidades

Conclusão: o sistema evolui de reativo para preventivo, reduzindo riscos críticos de negócio.

⸻

💻 Exemplo de Implementação (Clean Code)

public class PricingService {

    public Money calculateFinalAmount(Order order, Coupon coupon, Payment payment) {
        ensurePaymentApproved(payment);
        ensureCouponApplicable(coupon, order);

        return applyDiscount(order, coupon);
    }

    private void ensurePaymentApproved(Payment payment) {
        if (payment == null || !payment.isAuthorized()) {
            throw new BusinessException("Pagamento não autorizado");
        }
    }

    private void ensureCouponApplicable(Coupon coupon, Order order) {
        if (coupon == null || !coupon.isActive()) {
            throw new BusinessException("Cupom inválido");
        }

        if (!coupon.isApplicableTo(order)) {
            throw new BusinessException("Cupom não aplicável ao pedido");
        }
    }

    private Money applyDiscount(Order order, Coupon coupon) {
        return order.getAmount().discount(coupon.getDiscountRate());
    }
}

:::
