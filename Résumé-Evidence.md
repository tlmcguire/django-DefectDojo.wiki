# Résumé Evidence

## DefectDojo Course Project

1. **Implemented per-product engagement numbering in Django and used PostgreSQL row locks to prevent duplicates.**  
   [Feature commit](https://github.com/tlmcguire/django-DefectDojo/commit/1906c805b8b15c84de8f4b0186ab24759d0902e1) — the allocation code locks the Product row inside a transaction, and a database constraint enforces uniqueness within each Product.

2. **Added eight Django tests covering number allocation, rollback, product moves, and API and UI visibility.**  
   [Engagement numbering test suite](https://github.com/tlmcguire/django-DefectDojo/blob/1906c805b8b15c84de8f4b0186ab24759d0902e1/unittests/test_engagement_numbering.py) · [Recorded test results](https://github.com/tlmcguire/django-DefectDojo/commit/1b637d81756d34fa522deeae30533012f08d09f7)

3. **Documented architecture and security trade-offs in nine diagrams and two architecture decision records.**  
   [Software Architecture Document](https://github.com/tlmcguire/django-DefectDojo/blob/7d9f46295e42730443a8202c65326e0705d33c36/docs/SAD.md) · [Diagram sources](https://github.com/tlmcguire/django-DefectDojo/tree/7d9f46295e42730443a8202c65326e0705d33c36/docs/sad-diagrams)