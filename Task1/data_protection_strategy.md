# Стратегия защиты данных и механизм тегирования
## Компания «Медикаменте»

---

## 1. Классификация и категоризация данных

### 1.1 Уровни конфиденциальности данных

| Уровень | Описание | Примеры данных | Метка |
|---------|----------|----------------|-------|
| **КРИТИЧЕСКИЙ** | Особые категории ПДн, медицинские данные | Диагнозы, анализы, биометрия | `CRITICAL` |
| **КОНФИДЕНЦИАЛЬНЫЙ** | Базовые ПДн, финансовые данные | ФИО, телефон, платежи | `CONFIDENTIAL` |
| **ОГРАНИЧЕННЫЙ** | Корпоративные данные, служебная информация | Отчеты, статистика без ПДн | `RESTRICTED` |
| **ВНУТРЕННИЙ** | Общедоступная внутри организации информация | Расписания, объявления | `INTERNAL` |

### 1.2 Категории данных по доменам

#### Домен "Пациент"
```yaml
PATIENT_DOMAIN:
  basic_pii:
    - full_name: {level: CONFIDENTIAL, retention: "7 лет"}
    - birth_date: {level: CONFIDENTIAL, retention: "7 лет"}
    - phone: {level: CONFIDENTIAL, retention: "3 года"}
    - email: {level: CONFIDENTIAL, retention: "3 года"}
  
  extended_pii:
    - address: {level: CONFIDENTIAL, retention: "7 лет"}
    - workplace: {level: RESTRICTED, retention: "3 года"}
    - emergency_contact: {level: CONFIDENTIAL, retention: "7 лет"}
  
  medical_data:
    - diagnosis: {level: CRITICAL, retention: "25 лет"}
    - lab_results: {level: CRITICAL, retention: "25 лет"}
    - medical_history: {level: CRITICAL, retention: "25 лет"}
    - prescriptions: {level: CRITICAL, retention: "25 лет"}
```

#### Домен "Сотрудник"
```yaml
EMPLOYEE_DOMAIN:
  hr_data:
    - employee_id: {level: RESTRICTED, retention: "75 лет"}
    - salary: {level: CONFIDENTIAL, retention: "75 лет"}
    - performance: {level: RESTRICTED, retention: "5 лет"}
  
  medical_access:
    - specialization: {level: INTERNAL, retention: "5 лет"}
    - license_number: {level: RESTRICTED, retention: "indefinite"}
```

#### Домен "Финансы"
```yaml
FINANCIAL_DOMAIN:
  payment_data:
    - transaction_id: {level: RESTRICTED, retention: "5 лет"}
    - amount: {level: CONFIDENTIAL, retention: "5 лет"}
    - bank_details: {level: CRITICAL, retention: "5 лет"}
    - contract_terms: {level: CONFIDENTIAL, retention: "7 лет"}
```

---

## 2. Система тегирования данных

### 2.1 Структура тегов

```json
{
  "data_tag": {
    "classification": "CRITICAL|CONFIDENTIAL|RESTRICTED|INTERNAL",
    "domain": "PATIENT|EMPLOYEE|FINANCIAL|OPERATIONAL",
    "category": "PII|MEDICAL|BIOMETRIC|FINANCIAL|HR",
    "retention_period": "3Y|5Y|7Y|25Y|INDEFINITE",
    "access_level": "L1|L2|L3|L4",
    "encryption_required": true,
    "audit_required": true,
    "anonymization_method": "PSEUDONYMIZE|MASK|ENCRYPT|DELETE",
    "legal_basis": "CONSENT|MEDICAL_TREATMENT|LEGAL_OBLIGATION",
    "created_at": "ISO8601_timestamp",
    "data_subject_id": "unique_patient_identifier"
  }
}
```

### 2.2 Примеры тегированных данных

#### Медицинская карта пациента
```json
{
  "patient_record": {
    "patient_id": "P12345",
    "data": {
      "name": "Иванов Иван Иванович",
      "diagnosis": "Гипертония 2 степени",
      "lab_result": "Холестерин 6.2 ммоль/л"
    },
    "tags": {
      "classification": "CRITICAL",
      "domain": "PATIENT", 
      "category": "MEDICAL",
      "retention_period": "25Y",
      "access_level": "L4",
      "encryption_required": true,
      "audit_required": true,
      "anonymization_method": "PSEUDONYMIZE",
      "legal_basis": "MEDICAL_TREATMENT"
    }
  }
}
```

#### Платежная информация
```json
{
  "payment_record": {
    "payment_id": "PAY67890",
    "data": {
      "patient_id": "P12345",
      "amount": 5000,
      "card_number": "**** **** **** 1234"
    },
    "tags": {
      "classification": "CONFIDENTIAL",
      "domain": "FINANCIAL",
      "category": "FINANCIAL", 
      "retention_period": "5Y",
      "access_level": "L3",
      "encryption_required": true,
      "audit_required": true,
      "anonymization_method": "MASK"
    }
  }
}
```

---

## 3. Методы защиты данных по категориям

### 3.1 Шифрование (Encryption)

#### Применяется для:
- **КРИТИЧЕСКИЙ уровень:** Все медицинские данные, биометрия
- **КОНФИДЕНЦИАЛЬНЫЙ уровень:** ПДн, финансовые данные

#### Методы:
```yaml
encryption_methods:
  at_rest:
    algorithm: "AES-256-GCM"
    key_management: "HSM или AWS KMS"
    key_rotation: "каждые 90 дней"
    
  in_transit:
    protocol: "TLS 1.3"
    cipher_suites: ["TLS_AES_256_GCM_SHA384"]
    certificate_management: "автоматическое обновление"
    
  in_processing:
    method: "Homomorphic encryption для вычислений"
    secure_enclaves: "Intel SGX или аналоги"
    key_isolation: "Изоляция ключей от данных"
```

### 3.2 Обфускация (Data Masking)

#### Применяется для:
- **КОНФИДЕНЦИАЛЬНЫЙ уровень:** ПДн в тестовых средах
- **ОГРАНИЧЕННЫЙ уровень:** Отчеты для менеджмента

#### Методы:
```yaml
masking_techniques:
  static_masking:
    - substitution: "Замена реальных значений на фиктивные"
    - shuffling: "Перемешивание значений в колонке"
    - number_variance: "Изменение числовых значений на ±10%"
    
  dynamic_masking:
    - format_preserving: "Сохранение формата данных"
    - conditional_masking: "Маскирование по условиям"
    - role_based_masking: "Разное маскирование для разных ролей"
    
  examples:
    phone_number: "+7 (***) ***-**-45"
    email: "i*****@*****.com"
    full_name: "И**** И**** И******"
```

### 3.3 Обезличивание (Pseudonymization & Anonymization)

#### Применяется для:
- **BI и аналитика:** Статистические отчеты
- **ML/AI обучение:** Машинное обучение без ПДн
- **Внешние интеграции:** API с партнерами

#### Методы:
```yaml
anonymization_techniques:
  pseudonymization:
    - tokenization: "Замена ПДн на токены"
    - hashing: "SHA-256 с солью"
    - encryption_with_key_separation: "Шифрование с отдельными ключами"
    
  k_anonymity:
    - k_value: "k ≥ 5"
    - quasi_identifiers: ["возраст", "пол", "район проживания"]
    - suppression: "Удаление уникальных значений"
    
  differential_privacy:
    - noise_injection: "Добавление статистического шума"
    - epsilon_value: "ε = 0.1 (высокая приватность)"
    - query_budget: "Ограничение количества запросов"
    
  data_synthesis:
    - synthetic_data_generation: "Генерация синтетических данных"
    - statistical_properties_preservation: "Сохранение статистических свойств"
    - privacy_guarantee: "Невозможность реидентификации"
```

---

## 4. Инструменты тегирования данных

### 4.1 Технологический стек

```yaml
tagging_infrastructure:
  metadata_store:
    primary: "Apache Atlas или Collibra"
    backup: "JSON-LD в PostgreSQL"
    
  tag_processing_engine:
    framework: "Apache NiFi или Kafka Streams"
    rules_engine: "Drools или Python Rules"
    
  discovery_tools:
    automated_classification: "Microsoft Purview или Alation"
    ml_classification: "Custom TensorFlow модели"
    
  policy_enforcement:
    data_access: "Apache Ranger"
    api_gateway: "Kong с custom plugins"
    
  monitoring:
    lineage_tracking: "DataHub или Apache Atlas"
    compliance_dashboard: "Grafana + custom panels"
```

### 4.2 Автоматическое тегирование

#### Правила классификации:
```python
classification_rules = {
    "CRITICAL": {
        "patterns": [
            r"диагноз|болезнь|заболевание|анализ|результат",
            r"группа\s+крови|давление|пульс|температура",
            r"рентген|узи|мрт|кт|биопсия"
        ],
        "columns": ["diagnosis", "lab_result", "medical_history"],
        "tables": ["patient_records", "lab_results", "medical_cards"]
    },
    
    "CONFIDENTIAL": {
        "patterns": [
            r"\b\d{4}\s?\d{6}\b",  # Паспорт РФ
            r"\+7\s?\d{3}\s?\d{3}-?\d{2}-?\d{2}",  # Телефон
            r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}"  # Email
        ],
        "columns": ["full_name", "phone", "email", "passport"],
        "data_types": ["PII", "FINANCIAL"]
    }
}
```

#### ML-модель для классификации:
```python
# Пример архитектуры модели
import tensorflow as tf

def create_classification_model():
    model = tf.keras.Sequential([
        tf.keras.layers.Embedding(vocab_size, 128),
        tf.keras.layers.LSTM(64, return_sequences=True),
        tf.keras.layers.LSTM(32),
        tf.keras.layers.Dense(64, activation='relu'),
        tf.keras.layers.Dropout(0.3),
        tf.keras.layers.Dense(len(classification_labels), activation='softmax')
    ])
    
    model.compile(
        optimizer='adam',
        loss='sparse_categorical_crossentropy',
        metrics=['accuracy']
    )
    
    return model
```

### 4.3 Валидация тегов

```yaml
tag_validation:
  automated_checks:
    - consistency_validation: "Проверка соответствия тегов содержимому"
    - completeness_check: "Все поля имеют теги"
    - accuracy_assessment: "ML-модель проверяет правильность тегов"
    
  manual_review:
    - critical_data_review: "100% проверка критических данных"
    - sample_review: "10% выборочная проверка остальных"
    - expert_validation: "Медицинский эксперт валидирует мед.данные"
    
  quality_metrics:
    - precision: ">95% для критических данных"
    - recall: ">98% для критических данных" 
    - false_positive_rate: "<2%"
```

---

## 5. Политики обработки данных по тегам

### 5.1 Матрица доступа

| Роль | CRITICAL | CONFIDENTIAL | RESTRICTED | INTERNAL |
|------|----------|-------------|-----------|----------|
| **Врач** | ✅ Полный | ✅ Полный | ✅ Полный | ✅ Полный |
| **Медсестра** | ✅ Своих пациентов | ✅ Ограниченный | ✅ Полный | ✅ Полный |
| **Администратор** | ❌ Запрещен | ✅ Ограниченный | ✅ Полный | ✅ Полный |
| **Кассир** | ❌ Запрещен | ✅ Только платежи | ✅ Финансовые | ✅ Полный |
| **IT-специалист** | ❌ Запрещен | ❌ Запрещен | ✅ Техническая | ✅ Полный |

### 5.2 Правила обработки

```yaml
processing_policies:
  CRITICAL:
    encryption: "AES-256-GCM обязательно"
    access_logging: "Все действия логируются"
    retention: "25 лет с момента последнего обращения"
    deletion: "Криптографическое удаление ключей"
    backup: "Зашифрованные бэкапы с отдельными ключами"
    
  CONFIDENTIAL:
    encryption: "AES-256-GCM обязательно"
    access_logging: "Доступ логируется"
    retention: "7 лет для медицинских, 5 лет для финансовых"
    masking: "Обязательно в тестовых средах"
    
  RESTRICTED:
    encryption: "AES-256 рекомендовано"
    access_control: "RBAC L2+"
    retention: "5 лет"
    
  INTERNAL:
    encryption: "Базовая защита"
    access_control: "Все авторизованные пользователи"
    retention: "3 года"
```

---

## 6. Управление жизненным циклом данных

### 6.1 Автоматические процессы

```python
# Пример автоматического управления
class DataLifecycleManager:
    def __init__(self):
        self.policies = load_retention_policies()
        self.scheduler = CronScheduler()
    
    def check_retention_policies(self):
        for tag_type, policy in self.policies.items():
            expired_data = self.find_expired_data(tag_type, policy['retention'])
            
            if policy['action'] == 'DELETE':
                self.secure_delete(expired_data)
            elif policy['action'] == 'ARCHIVE':
                self.archive_data(expired_data)
            elif policy['action'] == 'ANONYMIZE':
                self.anonymize_data(expired_data)
    
    def secure_delete(self, data_records):
        # Криптографическое удаление через уничтожение ключей
        for record in data_records:
            self.key_manager.destroy_key(record.encryption_key_id)
            self.audit_log.log_deletion(record.id, "RETENTION_POLICY")
```

### 6.2 Права субъектов данных

```yaml
data_subject_rights:
  right_to_access:
    implementation: "Self-service портал"
    response_time: "30 дней"
    format: "Структурированный JSON/PDF"
    
  right_to_rectification:
    implementation: "Форма запроса изменений"
    approval_workflow: "Медицинский персонал"
    response_time: "30 дней"
    
  right_to_erasure:
    implementation: "Запрос через портал или письменно"
    verification: "Подтверждение личности"
    exceptions: "Медицинские показания, правовые требования"
    
  right_to_portability:
    implementation: "Экспорт в стандартных форматах"
    formats: ["JSON", "XML", "CSV"]
    delivery: "Защищенная ссылка для скачивания"
    
  right_to_object:
    implementation: "Opt-out опции в системе"
    granular_control: "По типам обработки"
    notification: "Автоматические уведомления о статусе"
```

---

## 7. Мониторинг и соответствие требованиям

### 7.1 KPI безопасности данных

```yaml
security_metrics:
  data_protection:
    - encryption_coverage: ">99% для CRITICAL/CONFIDENTIAL"
    - access_violations: "<5 инцидентов в месяц"
    - unauthorized_access_attempts: "Real-time alerting"
    
  compliance:
    - gdpr_compliance_score: ">95%"
    - retention_policy_compliance: "100%"
    - data_subject_requests_fulfilled: ">98% в срок"
    
  operational:
    - tag_accuracy: ">95%"
    - false_positive_rate: "<3%"
    - data_discovery_coverage: ">99%"
```

### 7.2 Автоматические проверки

```python
# Пример системы мониторинга
class ComplianceMonitor:
    def __init__(self):
        self.rules_engine = ComplianceRulesEngine()
        self.alert_manager = AlertManager()
    
    def daily_compliance_check(self):
        violations = []
        
        # Проверка шифрования
        unencrypted_critical = self.find_unencrypted_data(['CRITICAL', 'CONFIDENTIAL'])
        if unencrypted_critical:
            violations.append({
                'type': 'ENCRYPTION_VIOLATION',
                'severity': 'HIGH',
                'count': len(unencrypted_critical)
            })
        
        # Проверка доступа
        access_violations = self.check_access_patterns()
        violations.extend(access_violations)
        
        # Проверка сроков хранения
        retention_violations = self.check_retention_policies()
        violations.extend(retention_violations)
        
        # Отправка алертов
        if violations:
            self.alert_manager.send_violations_report(violations)
    
    def generate_compliance_report(self):
        return {
            'data_inventory': self.get_data_inventory(),
            'protection_status': self.get_protection_status(),
            'access_patterns': self.get_access_patterns(),
            'violations': self.get_recent_violations(),
            'remediation_status': self.get_remediation_status()
        }
```

---

## 8. План внедрения

### 8.1 Поэтапное развертывание

#### Фаза 1: Основы (месяцы 1-2)
```yaml
phase_1:
  objectives:
    - "Базовая классификация данных"
    - "Внедрение шифрования для критических данных"
    - "Настройка базового RBAC"
    
  deliverables:
    - data_classification_schema
    - encryption_infrastructure
    - basic_access_controls
    - audit_logging_setup
    
  success_criteria:
    - "100% критических данных зашифровано"
    - "RBAC для всех пользователей"
    - "Аудит всех операций с CRITICAL данными"
```

#### Фаза 2: Автоматизация (месяцы 3-4)
```yaml
phase_2:
  objectives:
    - "Автоматическое тегирование"
    - "DLP система"
    - "Расширенные политики доступа"
    
  deliverables:
    - automated_tagging_system
    - dlp_implementation
    - abac_policies
    - data_lineage_tracking
    
  success_criteria:
    - "95% автоматическая классификация"
    - "Предотвращение утечек данных"
    - "Полная трассируемость данных"
```

#### Фаза 3: Интеграция (месяцы 5-6)
```yaml
phase_3:
  objectives:
    - "Безопасные API интеграции"
    - "Real-time мониторинг"
    - "Обезличивание для аналитики"
    
  deliverables:
    - secure_api_gateway
    - monitoring_dashboard
    - anonymization_service
    - compliance_reporting
    
  success_criteria:
    - "Безопасная интеграция с лабораторией"
    - "Real-time детекция аномалий"
    - "Соответствие всем нормативным требованиям"
```

### 8.2 Критерии успеха

```yaml
success_metrics:
  security:
    - zero_data_breaches: "0 инцидентов утечки данных"
    - encryption_coverage: "100% для CRITICAL/CONFIDENTIAL"
    - access_control_effectiveness: ">99%"
    
  compliance:
    - regulatory_compliance: "100% соответствие 152-ФЗ, 323-ФЗ"
    - audit_readiness: "Готовность к проверкам в любое время"
    - data_subject_rights: "100% выполнение запросов в срок"
    
  operational:
    - scalability_readiness: "Готовность к 5x росту"
    - automation_level: ">90% автоматизированных процессов"
    - user_satisfaction: ">95% удовлетворенность пользователей"
```

---

## Заключение

Предложенная стратегия защиты данных и механизм тегирования обеспечивают:

1. **Комплексную защиту** всех категорий конфиденциальных данных
2. **Автоматизацию процессов** безопасности и соответствия требованиям
3. **Масштабируемость** решения для растущего бизнеса
4. **Соответствие** всем нормативным требованиям РФ
5. **Готовность к интеграциям** с внешними партнерами
6. **Основу для BI/ML/AI** инициатив на базе обезличенных данных

Реализация данной стратегии позволит компании «Медикаменте» не только решить текущие проблемы безопасности, но и создать надежную основу для дальнейшего развития и масштабирования бизнеса.