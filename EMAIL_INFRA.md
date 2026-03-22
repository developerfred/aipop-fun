# Email Infrastructure Plan - AIPOP Fun

> Blueprint para construir infraestrutura própria de email.

## Status Atual

- ✅ **Domínio:** `aipop.fun`
- ✅ **Email Transactional:** `sales-aipopfun@agentmail.to` (AgentMail/SES)
- ⚠️ **Email Próprio:** Pending

---

## Opções de Infraestrutura

### Opção 1: AgentMail (Atual) ✅

**Prós:**
- Já configurado
- Sem manutenção
- Funciona imediatamente

**Contras:**
- Custo por email
- Limitações de volume

---

### Opção 2: Amazon SES Relay

**Arquitetura:**
```
Aplicação → Postfix → Amazon SES → Caixas de Entrada
```

**Prós:**
- Excelente deliverability
- Custo: $0.10/1,000 emails
- Altamente escalável
- Handles bounce/complaint

**Contras:**
- Requer conta AWS
- Configuração DNS necessária

**Custo Estimado:**
| Volume | Custo/mês |
|--------|-----------|
| 1,000 | $0.10 |
| 10,000 | $1.00 |
| 100,000 | $10.00 |

---

### Opção 3: Infra Própria Completa

**Arquitetura:**
```
Aplicação → Postfix (MTA) → IP Dedicado → Internet
                ↓
         OpenDKIM (assinatura)
         OpenDMARC (verificação)
```

**Prós:**
- Controlo total
- Sem vendor lock-in
- Mais barato em alto volume

**Contras:**
- IP precisa "aquecimento" (2-4 semanas)
- Manutenção contínua
- Deliverability variável
- Tempo de setup: 4-8 horas

**Custo Mensal:**
| Item | Custo |
|------|-------|
| VPS (2GB RAM) | $15 |
| IP dedicado | $5 |
| Domínio | $1 |
| **Total** | **~$21/mês** |

---

## Plano de Implementação - Opção 2 (SES Relay)

### Fase 1: Setup AWS SES

```bash
# 1. Criar conta AWS
# 2. Ir para SES (Simple Email Service)
# 3. Verificar domínio
#    AWS Console → SES → Domains → Verify New Domain
#    Adicionar DNS records:
#      - MX record
#      - SPF record  
#      - DKIM record (3 registros)
```

### Fase 2: Configurar Postfix

```bash
# Instalar
apt update && apt install -y postfix postfix-mysql

# Configurar relay
# /etc/postfix/main.cf

relayhost = [email-smtp.us-east-1.amazonaws.com]:587
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_use_tls = yes
smtp_tls_security_level = encrypt
smtp_tls_wrappermode = no
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
```

### Fase 3: Credenciais SASL

```bash
# Criar ficheiro de passwords
echo "[email-smtp.us-east-1.amazonaws.com]:587 AWS_USER:AWS_PASS" > /etc/postfix/sasl_passwd

# Gerar hash
postmap /etc/postfix/sasl_passwd

# Proteger
chmod 600 /etc/postfix/sasl_passwd
chmod 600 /etc/postfix/sasl_passwd.db
```

### Fase 4: DNS Records

```
# SPF Record
@   TXT  "v=spf1 include:amazonses.com ~all"

# DKIM (gerado pela AWS)
mail._domainkey  TXT  "v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3..."

# DMARC
_dmarc  TXT  "v=DMARC1; p=quarantine; rua=mailto:dmarc@aipop.fun"

# MX para receber emails
@   MX  10  mail.aipop.fun
mail   A   IP_DO_SERVIDOR
```

### Fase 5: Testar

```bash
# Testar envio
echo "Test body" | sendmail -v destino@exemplo.com

# Ver logs
tail -f /var/log/mail.log

# Verificar entrega
# AWS Console → SES → Deliveries
```

---

## Configuração de Segurança

### SPF (Sender Policy Framework)

```
v=spf1 include:amazonses.com ~all
```

### DKIM (DomainKeys Identified Mail)

```bash
# AWS SES → Domain Verification → DKIM Verification
# AWS gera automaticamente 3 registros CNAME
```

### DMARC (Domain-based Message Authentication)

```
v=DMARC1; p=quarantine; rua=mailto:dmarc@aipop.fun; pct=100
```

**Políticas:**
- `p=none` - Monitoring only
- `p=quarantine` - Suspeitos para spam
- `p=reject` - Rejeitar todos falhados

---

## Para Cold Email (Marketing)

### Requisitos Legais

| Lei | Requisitos |
|-----|------------|
| **CAN-SPAM (EUA)** | Unsubscribe, endereço físico, cabeçalho verdadeiro |
| **GDPR (EU)** | Consentimento explícito, direito ao delete |
| **LGPD (Brasil)** | Consentimento, finalidade, direito à eliminação |

### Configuração Adicional

```bash
# Unsubscribe header (RFC 8058)
header_checks = regexp:/etc/postfix/header_checks

# List-Unsubscribe-Post
add_header = List-Unsubscribe-Post: List-Unsubscribe=One-Click
add_header = List-Unsubscribe: <mailto:unsubscribe@aipop.fun>
```

### IP Warming Schedule

| Semana | Volume Diário |
|--------|---------------|
| 1 | 50 |
| 2 | 100 |
| 3 | 250 |
| 4 | 500 |
| 5 | 1,000 |
| 6+ | 2,000+ |

---

## Monitorização

### Métricas a Acompanhar

```bash
# Setup Prometheus metrics
# - Delivery rate
# - Bounce rate  
# - Complaint rate
# - Open rate
# - Click rate
```

### Alertas

| Métrica | Threshold | Ação |
|---------|-----------|------|
| Bounce rate | > 5% | Pausar envio |
| Complaint rate | > 0.1% | Investigar |
| Delivery rate | < 95% | Verificar DNS |

---

## Backup e Recovery

```bash
# Backup configurações
cp -r /etc/postfix /backup/postfix.$(date +%Y%m%d)
cp /etc/opendkim /backup/opendkim.$(date +%Y%m%d)

# Verificação
postfix check
opendkim-testkey -d aipop.fun -s mail
```

---

## Comandos Úteis

```bash
# Reiniciar Postfix
systemctl restart postfix

# Ver queue
mailq
postqueue -p

# Limpar queue
postsuper -d ALL

# Forçar entrega
postqueue -f

# Ver logs
tail -f /var/log/mail.log | grep -i 'aipop\|sendmail'

# Testar SMTP
swaks -t destino@exemplo.com -s localhost
```

---

## Referências

- [AWS SES Documentation](https://docs.aws.amazon.com/ses/)
- [Postfix Configuration](http://www.postfix.org/documentation.html)
- [DMARC Specification](https://dmarc.org/overview/)
- [CAN-SPAM Requirements](https://www.ftc.gov/tips-advice/business-center/guidance/can-spam-act-compliance-guide-business)

---

## Checklist de Implementação

- [ ] Criar conta AWS
- [ ] Verificar domínio no SES
- [ ] Gerar SMTP credentials
- [ ] Configurar Postfix
- [ ] Adicionar DNS records
- [ ] Testar envio
- [ ] Configurar monitoring
- [ ] Implementar unsubscribe
- [ ] Setup bounce handling
- [ ] Documentar credenciais

---

**Última atualização:** 2026-03-22
**Próximo passo:** Configurar AWS SES e Postfix
