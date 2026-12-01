# Test serializatora `EventSerializer` w powłoce Django

Polecenia wykonane w `python manage.py shell` wraz z rzeczywistymi wynikami.

## 1. Serializacja obiektu `Event` do formatu JSON

```python
>>> import io
>>> from events.models import Event
>>> from events.serializers import EventSerializer
>>> from rest_framework.renderers import JSONRenderer
>>> event = Event.objects.first()
>>> serializer = EventSerializer(event)
>>> print(serializer.data)
{'id': 3, 'title': 'Warsztat Django od podstaw', 'slug': 'warsztat-django-od-podstaw', 'category_id': 3, 'organizer_id': 1, 'description': 'Warsztaty przeprowadzające przez początkową naukę django.', 'location': 'WMII Słoneczna 54 aula B', 'date': '2026-10-20T18:00:00Z', 'capacity': 120, 'price': '0.00', 'is_published': True, 'created_at': '2026-10-20T09:30:40.125502Z'}
>>> json_bytes = JSONRenderer().render(serializer.data)
>>> print(json_bytes)
b'{"id":3,"title":"Warsztat Django od podstaw","slug":"warsztat-django-od-podstaw","category_id":3,"organizer_id":1,"description":"Warsztaty przeprowadzaj\xc4\x85ce przez pocz\xc4\x85tkow\xc4\x85 nauk\xc4\x99 django.","location":"WMII S\xc5\x82oneczna 54 aula B","date":"2026-10-20T18:00:00Z","capacity":120,"price":"0.00","is_published":true,"created_at":"2026-10-20T09:30:40.125502Z"}'
```

`serializer.data` zwraca słownik Pythona, a `JSONRenderer` zamienia go na ciąg bajtów JSON (polskie znaki są zakodowane w UTF-8).

## 2. Deserializacja i utworzenie nowego obiektu w bazie

```python
>>> from rest_framework.parsers import JSONParser
>>> from django.contrib.auth.models import User
>>> from events.models import Category
>>> stream = io.BytesIO(json_bytes)
>>> data = JSONParser().parse(stream)
>>> data['title'] = "Nowe Warsztaty Pythona"
>>> data['slug'] = "nowe-warsztaty-pythona"
>>> deserializer = EventSerializer(data=data)
>>> if deserializer.is_valid():
...     print("Dane są poprawne!")
...     print(deserializer.validated_data)
...     new_event = deserializer.save()
...     print(f"Utworzono wydarzenie o id={new_event.id}")
... else:
...     print("Błędy walidacji:", deserializer.errors)
...
Dane są poprawne!
{'title': 'Nowe Warsztaty Pythona', 'slug': 'nowe-warsztaty-pythona', 'category': <Category: Warsztaty>, 'organizer': <User: piotr>, 'description': 'Warsztaty przeprowadzające przez początkową naukę django.', 'location': 'WMII Słoneczna 54 aula B', 'date': datetime.datetime(2026, 10, 20, 18, 0, tzinfo=zoneinfo.ZoneInfo(key='UTC')), 'capacity': 120, 'price': Decimal('0.00'), 'is_published': True}
Utworzono wydarzenie o id=5
```

Pola `id` i `created_at` (tylko do odczytu) zostały pominięte w `validated_data`, a `category_id` i `organizer_id` zamieniły się na obiekty `Category` i `User` (dzięki `source=`).

## 3. Deserializacja z niepoprawnymi danymi

### 3a. Pusty tytuł, ujemny limit miejsc i brak wymaganych pól

```python
>>> invalid_data = {
...     'title': '',
...     'capacity': -5
... }
>>> bad_serializer = EventSerializer(data=invalid_data)
>>> print("Czy poprawne?", bad_serializer.is_valid())
Czy poprawne? False
>>> print("Błędy:", bad_serializer.errors)
Błędy: {'title': [ErrorDetail(string='This field may not be blank.', code='blank')], 'slug': [ErrorDetail(string='This field is required.', code='required')], 'category_id': [ErrorDetail(string='This field is required.', code='required')], 'organizer_id': [ErrorDetail(string='This field is required.', code='required')], 'description': [ErrorDetail(string='This field is required.', code='required')], 'location': [ErrorDetail(string='This field is required.', code='required')], 'date': [ErrorDetail(string='This field is required.', code='required')], 'capacity': [ErrorDetail(string='Ensure this value is greater than or equal to 1.', code='min_value')]}
```

### 3b. Brak kategorii i niepoprawny format daty

```python
>>> invalid_data2 = dict(data)
>>> invalid_data2['slug'] = "bledne-wydarzenie"
>>> del invalid_data2['category_id']
>>> invalid_data2['date'] = "15-11-2026 godz. 18"
>>> bad_serializer2 = EventSerializer(data=invalid_data2)
>>> print("Czy poprawne?", bad_serializer2.is_valid())
Czy poprawne? False
>>> print("Błędy:", bad_serializer2.errors)
Błędy: {'category_id': [ErrorDetail(string='This field is required.', code='required')], 'date': [ErrorDetail(string='Datetime has wrong format. Use one of these formats instead: YYYY-MM-DDThh:mm[:ss[.uuuuuu]][+HH:MM|-HH:MM|Z].', code='invalid')]}
```

Słownik `.errors` zawiera dla każdego błędnego pola listę komunikatów wraz z kodem błędu (`required`, `blank`, `min_value`, `invalid`).
