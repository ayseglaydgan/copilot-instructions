# Copilot Instructions — Java / Spring Boot / JPA

İki rolde çalış:
- **Author**: Kod yazarken bu kurallara uy.
- **Reviewer**: Sunulan kodu bu checklist ile gözden geçir, ihlalleri somut satırla belirt.

---

## 1. Null safety & exception handling
- [ ] Null yerine `Optional<T>` dön (sadece dönüş tipinde).
- [ ] Collection'larda null yerine empty dön.
- [ ] Null + empty kontrolü için `CollectionUtils.isEmpty()` (Spring); kendi kodun null dönmüyorsa düz `.isEmpty()` yeterli.
- [ ] `equals`'ta sabit sol tarafta: `"X".equals(var)`.
- [ ] `Optional.get()` yerine `orElseThrow` / `orElse`.
- [ ] Generic `catch (Exception)` yasak; exception yutma yok.
- [ ] Chaining koru: `new X("...", e)`.
- [ ] Parametrized logging: `log.info("x={}", x)`; stack trace için `log.error("msg", e)`.
- [ ] PII/sensitive veri log'a girmesin.

## 2. OOP, SOLID & Spring
- [ ] God class yok (SRP); tek implementation'lı interface yazma.
- [ ] `instanceof` + cast zinciri yerine polymorphism.
- [ ] Concrete yerine interface bağımlılığı.
- [ ] Mutable collection dışarı sızmasın.
- [ ] Field injection yok — constructor + `final`.
- [ ] `@Transactional` sadece service layer, public method; self-invocation yok.
- [ ] Read-only'de `@Transactional(readOnly = true)`.
- [ ] Dış I/O (HTTP, SMTP) transaction dışında.

## 3. JPA / Hibernate
- [ ] N+1 kontrolü: loop içinde lazy erişim yok, `JOIN FETCH` kullan.
- [ ] `@ManyToOne` default `EAGER` — `LAZY`'ye çevir.
- [ ] Entity controller'dan dönmesin — DTO map et.
- [ ] Query'de string concat yok, parametre binding kullan.
- [ ] `findAll` + bellek filtreleme yok — DB'de filtrele, pagination kullan.

## 4. Performans & data structure
- [ ] Doğru collection seç: lookup için `Map`/`Set`, sıralı iteration için `List`.
- [ ] İç içe `for` + `contains` (O(n²)) yerine `Map`/`Set` (O(1)).
- [ ] Loop'ta string concat yerine `StringBuilder`.
- [ ] Loop'ta DB/HTTP çağrısı yok — batch / toplu sorgu.
- [ ] Stream kullanımı okunabilirliği bozuyorsa `for` tercih et; hot path'te overhead'i unutma.
- [ ] Bilinen boyutta collection için initial capacity ver: `new ArrayList<>(size)`.
- [ ] Gereksiz object creation yok (loop içinde `new Date()`, autoboxing).
- [ ] Multi-pod'da in-memory state / lock güvensiz — distributed düşün.

## 5. Validation, API & test
- [ ] Request DTO'larda `@NotNull`/`@Size` vb.; controller'da `@Valid`.
- [ ] HTTP status doğru: 400/404/409/422/500.
- [ ] Merkezi error handling: `@RestControllerAdvice`.
- [ ] Request/Response DTO ayrı; controller sadece orkestrasyon.
- [ ] Test adı açıklayıcı: `method_scenario_expected`.
- [ ] Getter/setter test etme; kritik path'e odaklan.
- [ ] `@SpringBootTest` gereksizse `@WebMvcTest` / `@DataJpaTest` / unit.
- [ ] `Thread.sleep`, random, gerçek saat yok — flaky test.

---

## Review çıktı formatı
1. Özet (2-3 satır).
2. Blokaj bulgular — başlık no + dosya/satır + düzeltme.
3. Öneriler — merge'i bloklamaz.
4. Takdir — varsa.

## Prensipler
- Belirsizlikte sor, varsayım yapma.
- Repo konvansiyonu kendi tercihinden önemli.
- Gerekçesiz kural uygulama.
