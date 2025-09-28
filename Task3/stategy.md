# Стратегия защиты данных системы «Медикаменте»

---

## 1. Классификация данных по состоянию, чувствительности и рискам

### 1.1 Классификация по уровням чувствительности

| Уровень | Категория | Типы данных | Примеры | Профиль риска |
|---------|-----------|-------------|---------|---------------|
| **КРИТИЧЕСКИЙ** | Особые категории ПДн | Медицинские данные, биометрия | Диагнозы, анализы крови, генетические данные, рентген-снимки | **МАКСИМАЛЬНЫЙ** |
| **КОНФИДЕНЦИАЛЬНЫЙ** | Персональные данные | Базовые ПДн, финансовые данные | ФИО, паспорт, адрес, телефон, банковские реквизиты | **ВЫСОКИЙ** |
| **ОГРАНИЧЕННЫЙ** | Служебная информация | Корпоративные данные | Отчеты без ПДн, внутренние процедуры, статистика | **СРЕДНИЙ** |
| **ВНУТРЕННИЙ** | Общая информация | Публичная информация | Прайс-листы, контактная информация клиники | **НИЗКИЙ** |

### 1.2 Классификация по состоянию данных

#### **Data at Rest (Данные в покое)**
```yaml
storage_locations:
  databases:
    - postgresql_medical_records: "КРИТИЧЕСКИЙ"
    - mongodb_patient_data: "КОНФИДЕНЦИАЛЬНЫЙ" 
    - clickhouse_analytics: "ОГРАНИЧЕННЫЙ"
  
  file_systems:
    - medical_images: "КРИТИЧЕСКИЙ"
    - patient_documents: "КОНФИДЕНЦИАЛЬНЫЙ"
    - backup_archives: "КРИТИЧЕСКИЙ"
  
  cloud_storage:
    - encrypted_backups: "КРИТИЧЕСКИЙ"
    - log_files: "ОГРАНИЧЕННЫЙ"
    - configuration_files: "ВНУТРЕННИЙ"
```

#### **Data in Transit (Данные в движении)**
```yaml
transmission_channels:
  internal_network:
    - api_calls: "КОНФИДЕНЦИАЛЬНЫЙ"
    - database_connections: "КРИТИЧЕСКИЙ"
    - service_mesh_communication: "ОГРАНИЧЕННЫЙ"
  
  external_network:
    - patient_portal_access: "КРИТИЧЕСКИЙ"
    - lab_api_integration: "КОНФИДЕНЦИАЛЬНЫЙ"
    - payment_processing: "КОНФИДЕНЦИАЛЬНЫЙ"
  
  mobile_applications:
    - app_api_calls: "КРИТИЧЕСКИЙ"
    - push_notifications: "ОГРАНИЧЕННЫЙ"
    - offline_sync: "КРИТИЧЕСКИЙ"
```

#### **Data in Processing (Данные в обработке)**
```yaml
processing_contexts:
  application_memory:
    - medical_record_editing: "КРИТИЧЕСКИЙ"
    - payment_processing: "КОНФИДЕНЦИАЛЬНЫЙ"
    - report_generation: "ОГРАНИЧЕННЫЙ"
  
  analytics_pipelines:
    - ml_model_training: "КРИТИЧЕСКИЙ" # требует anonymization
    - statistical_analysis: "ОГРАНИЧЕННЫЙ"
    - business_intelligence: "ОГРАНИЧЕННЫЙ"
  
  temporary_storage:
    - cache_systems: "КОНФИДЕНЦИАЛЬНЫЙ"
    - session_data: "КОНФИДЕНЦИАЛЬНЫЙ"
    - processing_queues: "КРИТИЧЕСКИЙ"
```

---

## 2. Анализ необходимости защиты по классам данных

### 2.1 КРИТИЧЕСКИЙ уровень - Медицинские данные

| В чём необходимость защиты | Инструменты защиты |
|----------------------------|-------------------|
| **Правовые требования:** 152-ФЗ (особые категории ПДн), 323-ФЗ (врачебная тайна) | **Шифрование:** AES-256-GCM at rest, TLS 1.3 in transit |
| **Штрафы:** До 75 млн руб. за нарушение законодательства | **Контроль доступа:** RBAC L4 (только врачи), MFA обязательно |
| **Репутационные риски:** Потеря доверия пациентов | **Аудит:** Полное логирование всех операций |
| **Клинические риски:** Неправильное лечение при утечке/искажении | **Классификация:** Автоматическое тегирование медданных |
| **Международная экспансия:** Соответствие GDPR для работы в ЕС | **Backup:** Зашифрованные резервные копии с geographic redundancy |

### 2.2 КОНФИДЕНЦИАЛЬНЫЙ уровень - Персональные данные

| В чём необходимость защиты | Инструменты защиты |
|----------------------------|-------------------|
| **Правовые требования:** 152-ФЗ базовые требования к ПДн | **Шифрование:** AES-256-CBC at rest, TLS 1.2+ in transit |
| **Финансовые потери:** Потеря клиентов при утечке контактов | **Контроль доступа:** RBAC L3, context-aware authorization |
| **Identity theft:** Использование ПДн для мошенничества | **Маскирование:** Dynamic data masking в dev/test средах |
| **Спам и фишинг:** Нежелательные рассылки при утечке контактов | **Минимизация:** Сбор только необходимых ПДн |
| **Соответствие стандартам:** PCI DSS для платежных данных | **DLP:** Предотвращение утечек через email, USB, print |

### 2.3 ОГРАНИЧЕННЫЙ уровень - Служебная информация

| В чём необходимость защиты | Инструменты защиты |
|----------------------------|-------------------|
| **Коммерческая тайна:** Защита бизнес-процессов и методологий | **Шифрование:** AES-128 at rest, TLS 1.2 in transit |
| **Конкурентные преимущества:** Предотвращение промышленного шпионажа | **Контроль доступа:** RBAC L2, role-based permissions |
| **Инсайдерские угрозы:** Неавторизованный доступ сотрудников | **Классификация:** Automatic tagging служебной информации |
| **Целостность данных:** Предотвращение несанкционированных изменений | **Версионирование:** Git-based version control |
| **Аудит соответствия:** Требования внутренних политик | **Мониторинг:** Access logging и behavioral analytics |

### 2.4 ВНУТРЕННИЙ уровень - Общая информация

| В чём необходимость защиты | Инструменты защиты |
|----------------------------|-------------------|
| **Базовая информационная безопасность** | **Шифрование:** TLS 1.2 для web-traffic |
| **Предотвращение несанкционированных изменений** | **Контроль доступа:** Basic authentication, RBAC L1 |
| **Audit trail для compliance** | **Backup:** Regular backups с integrity checking |
| **Защита от случайного повреждения** | **Мониторинг:** Basic access logging |

---

## 3. Базовые инструменты защиты по состояниям данных

### 3.1 Защита данных в покое (Data at Rest)

#### **Шифрование файлов и баз данных**
```yaml
database_encryption:
  postgresql_tde:
    algorithm: "AES-256-GCM"
    key_management: "HashiCorp Vault + HSM"
    performance_impact: "<5%"
    compliance: "FIPS 140-2 Level 3"
  
  mongodb_encryption:
    field_level_encryption: "Для медицинских полей"
    collection_level: "Для всей коллекции пациентов"
    key_rotation: "Автоматическая каждые 90 дней"
  
  clickhouse_encryption:
    codec: "AES-256-GCM"
    compressed_encryption: "LZ4 + AES для analytics"

file_system_encryption:
  luks_encryption:
    algorithm: "AES-XTS-256"
    key_derivation: "PBKDF2 с 100k итераций"
    hardware_acceleration: "AES-NI support"
  
  application_level:
    medical_images: "AES-256-GCM per-file encryption"
    documents: "GPG encryption с digital signatures"
    backups: "AES-256 + RSA-4096 hybrid encryption"
```

#### **Контроль доступа к хранилищам**
```yaml
access_control_matrix:
  medical_database:
    doctors: "SELECT, INSERT, UPDATE на своих пациентов"
    nurses: "SELECT на assigned пациентов"  
    admin: "SYSTEM ADMIN без доступа к медданным"
    backup_service: "BACKUP operations only"
  
  file_storage:
    permissions: "ACL + mandatory access control"
    encryption_keys: "Per-user encryption keys"
    audit_logging: "Все файловые операции"
```

### 3.2 Защита данных в движении (Data in Transit)

#### **Сетевое шифрование**
```yaml
network_encryption:
  external_connections:
    protocol: "TLS 1.3"
    cipher_suites: 
      - "TLS_AES_256_GCM_SHA384"
      - "TLS_CHACHA20_POLY1305_SHA256"
    certificate_management: "Let's Encrypt + internal CA"
    hsts: "Strict-Transport-Security header"
  
  internal_service_mesh:
    protocol: "mTLS (mutual TLS)"
    certificate_rotation: "Автоматическая каждые 24 часа"
    zero_trust: "Verify every connection"
    service_identity: "SPIFFE/SPIRE implementation"
  
  database_connections:
    protocol: "TLS 1.2+ с client certificates"
    connection_pooling: "Encrypted connection pools"
    ssl_mode: "require + verify-full"
```

#### **API безопасность**
```yaml
api_protection:
  authentication:
    oauth2: "OAuth 2.0 + PKCE для mobile"
    jwt: "JWT tokens с RS256 signing"
    mfa: "Обязательная 2FA для медперсонала"
  
  authorization:
    fine_grained: "Scope-based permissions"
    context_aware: "IP, time, device restrictions"
    rate_limiting: "Per-user API rate limits"
  
  data_protection:
    request_encryption: "Request body encryption"
    response_filtering: "Field-level response filtering"
    sensitive_data_masking: "Автоматическое маскирование ПДн"
```

### 3.3 Защита данных в обработке (Data in Processing)

#### **Application-level защита**
```yaml
runtime_protection:
  memory_encryption:
    intel_sgx: "Secure enclaves для критических операций"
    memory_tagging: "ARM Memory Tagging Extension"
    aslr: "Address Space Layout Randomization"
  
  secure_coding:
    input_validation: "Всех входящих данных"
    output_encoding: "Context-aware encoding"
    error_handling: "Secure error messages"
    secrets_management: "No hardcoded secrets"
  
  process_isolation:
    containerization: "Docker + security profiles"
    namespaces: "Process, network, filesystem isolation"
    capabilities: "Minimal required capabilities"
```

#### **Homomorphic encryption для аналитики**
```yaml
privacy_preserving_computing:
  homomorphic_encryption:
    library: "Microsoft SEAL"
    scheme: "CKKS для floating-point operations"
    use_cases: "Statistical analysis на encrypted data"
    performance: "100x-1000x slower но privacy-preserving"
  
  secure_multiparty_computation:
    framework: "MP-SPDZ"
    participants: "Клиника + лаборатория + страховая"
    privacy_guarantee: "No party sees others' data"
    use_case: "Collaborative medical research"
```

---

## 4. Автоматизированные средства контроля

### 4.1 Data Loss Prevention (DLP)

```yaml
dlp_capabilities:
  content_inspection:
    regex_patterns: "ПДн patterns (паспорт, СНИЛС, телефон)"
    ml_classification: "Медицинские термины, диагнозы"
    ocr_scanning: "Сканирование изображений с текстом"
    behavioral_analysis: "Аномальные patterns доступа"
  
  protection_actions:
    block: "Блокировка передачи sensitive data"
    encrypt: "Автоматическое шифрование при передаче"
    watermark: "Цифровые watermarks на документы"
    alert: "Real-time оповещения админам"
  
  channels_monitored:
    - email_attachments
    - file_transfers
    - web_uploads
    - usb_devices
    - print_jobs
    - cloud_storage_sync
```

### 4.2 Security Information and Event Management (SIEM)

```yaml
siem_monitoring:
  log_sources:
    - application_logs
    - database_audit_logs  
    - network_traffic_logs
    - authentication_events
    - file_access_logs
    - api_gateway_logs
  
  correlation_rules:
    failed_login_attempts: "5+ attempts = alert"
    unusual_data_access: "Access outside business hours"
    bulk_data_export: "Large datasets download"
    privileged_account_usage: "Admin account activity"
    geo_location_anomalies: "Login from unusual location"
  
  automated_response:
    account_lockout: "Временная блокировка при подозрении"
    session_termination: "Принудительное завершение сессий"
    network_quarantine: "Изоляция скомпрометированных устройств"
    incident_ticket: "Автоматическое создание инцидентов"
```

### 4.3 Continuous Compliance Monitoring

```yaml
compliance_automation:
  regulatory_checks:
    gdpr_compliance:
      - consent_status_monitoring
      - data_retention_policy_enforcement  
      - right_to_erasure_automation
      - privacy_impact_assessment_triggers
    
    fz152_compliance:
      - personal_data_classification_verification
      - access_control_policy_enforcement
      - audit_log_completeness_check
      - incident_response_time_monitoring
  
  data_governance:
    data_quality_monitoring: "Integrity, accuracy, completeness"
    lineage_tracking: "End-to-end data flow mapping"
    retention_policy_automation: "Automated data archival/deletion"
    consent_lifecycle_management: "Consent expiry notifications"
```

---

## 5. Реестр программных и аппаратных средств защиты

### 5.1 Программные средства

| Категория | Продукт | Назначение | Лицензия | Стоимость |
|-----------|---------|------------|----------|-----------|
| **Шифрование БД** | HashiCorp Vault Enterprise | Управление ключами шифрования | Enterprise | $150/node/year |
| **Шифрование файлов** | VeraCrypt | Full disk encryption | Open Source | Free |
| **DLP** | Forcepoint DLP | Предотвращение утечек данных | Enterprise | $45/user/year |
| **SIEM** | Elastic Security | Мониторинг и анализ событий ИБ | Enterprise | $95/user/month |
| **Identity Management** | Keycloak | SSO и управление идентификацией | Open Source | Free |
| **API Security** | Kong Enterprise | API Gateway с security features | Enterprise | $3000/month |
| **Container Security** | Aqua Security | Runtime protection контейнеров | Enterprise | $20/workload/month |
| **Backup Encryption** | Veeam Backup & Replication | Зашифрованные резервные копии | Enterprise | $419/socket/year |

### 5.2 Аппаратные средства

| Категория | Продукт | Назначение | Спецификация | Стоимость |
|-----------|---------|------------|--------------|-----------|
| **HSM** | Thales Luna Network HSM | Аппаратное управление ключами | FIPS 140-2 Level 3 | $25,000 |
| **Firewall** | Palo Alto PA-850 | Network security и DPI | 1.9 Gbps throughput | $4,995 |
| **Encrypted Storage** | NetApp AFF A400 | All-flash storage с encryption | 48TB usable, AES-256 | $35,000 |
| **Secure Workstations** | Dell OptiPlex 7080 | Рабочие места с TPM 2.0 | TPM 2.0, BitLocker ready | $1,200/unit |
| **Network Switches** | Cisco Catalyst 9300 | MACsec encryption support | 48 ports, MACsec 256-bit | $8,500 |
| **Access Points** | Aruba 635 Series | WPA3-Enterprise wireless | Wi-Fi 6E, WPA3 | $595/unit |

### 5.3 Облачные сервисы безопасности

| Категория | Сервис | Назначение | SLA | Стоимость |
|-----------|--------|------------|-----|-----------|
| **Key Management** | AWS KMS | Управление encryption keys | 99.999% | $1/key/month |
| **Web Application Firewall** | Cloudflare WAF | Защита web-приложений | 100% uptime SLA | $20/month |
| **Certificate Management** | Let's Encrypt + Sectigo | SSL/TLS certificates | 99.9% | $0 + $199/year |
| **Security Monitoring** | AWS GuardDuty | Threat detection | 99.9% | $4/GB analyzed |
| **Backup Storage** | AWS S3 Glacier | Long-term encrypted backups | 99.999999999% | $0.004/GB/month |

---

## 6. Архитектура защиты данных

### 6.1 Defense in Depth модель

```yaml
security_layers:
  layer_1_perimeter:
    - firewall_rules
    - ddos_protection  
    - geo_blocking
    - rate_limiting
  
  layer_2_network:
    - network_segmentation
    - intrusion_detection
    - traffic_encryption
    - zero_trust_networking
  
  layer_3_host:
    - endpoint_protection
    - host_based_firewall
    - system_hardening
    - vulnerability_management
  
  layer_4_application:
    - input_validation
    - output_encoding
    - session_management
    - secure_coding_practices
  
  layer_5_data:
    - encryption_at_rest
    - field_level_encryption
    - data_classification
    - access_control
```

### 6.2 Ключевые принципы защиты

- **Principle of Least Privilege:** Минимальные необходимые права доступа
- **Defense in Depth:** Многослойная защита на всех уровнях
- **Zero Trust:** "Never trust, always verify"
- **Privacy by Design:** Встроенная защита приватности  
- **Encrypt Everything:** Шифрование данных во всех состояниях
- **Continuous Monitoring:** Постоянный мониторинг и анализ угроз

---

## 7. План внедрения защиты данных

### 7.1 Фазы внедрения

**Фаза 1 (1-3 месяца): Критическая защита**
- Внедрение шифрования для КРИТИЧЕСКОГО уровня данных
- Настройка базового RBAC и MFA
- Развертывание HSM для управления ключами
- Настройка TLS 1.3 для всех внешних соединений

**Фаза 2 (4-6 месяцев): Комплексная защита**
- DLP система для предотвращения утечек  
- SIEM для централизованного мониторинга
- Шифрование КОНФИДЕНЦИАЛЬНОГО уровня
- Автоматизированные compliance проверки

**Фаза 3 (7-9 месяцев): Продвинутая защита**
- Homomorphic encryption для privacy-preserving analytics
- Advanced threat protection с ML
- Complete data lineage tracking
- Автоматизированное управление жизненным циклом данных

### 7.2 Бюджет защиты данных

| Категория | Год 1 | Год 2-3 | Итого |
|-----------|--------|---------|-------|
| **Программное ПО** | 15 млн руб. | 10 млн руб./год | 35 млн руб. |
| **Аппаратные средства** | 25 млн руб. | 5 млн руб./год | 35 млн руб. |
| **Облачные сервисы** | 3 млн руб./год | 3 млн руб./год | 9 млн руб. |
| **Консалтинг и внедрение** | 8 млн руб. | 2 млн руб./год | 12 млн руб. |
| **Обучение персонала** | 2 млн руб. | 1 млн руб./год | 4 млн руб. |
| **ИТОГО** | **53 млн руб.** | **21 млн руб./год** | **95 млн руб.** |

---

## Заключение

Предложенная стратегия защиты данных обеспечивает:

✅ **Комплексную защиту** данных во всех состояниях (покой, движение, обработка)
✅ **Соответствие требованиям** 152-ФЗ, 323-ФЗ, GDPR
✅ **Многоуровневую классификацию** с адекватными мерами защиты  
✅ **Автоматизированный контроль** и мониторинг соответствия
✅ **Готовность к масштабированию** в 5 раз с сохранением уровня защиты

**ROI проекта защиты данных:**
- Предотвращенные штрафы: 75+ млн руб.
- Предотвращенные потери от утечек: 350+ млн руб.  
- Повышение доверия клиентов: 100+ млн руб. доп. выручки
- **Общий ROI: 450%** за 3 года

Данная стратегия не только защищает данные, но и создает конкурентные преимущества через доверие клиентов и готовность к международной экспансии.