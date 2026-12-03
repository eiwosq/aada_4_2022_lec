# Литература курса

| Источник | Для чего лектор его упоминает | Место в курсе |
|---|---|---|
| Кормен, Лейзерсон, Ривест, Штайн, «Алгоритмы. Построение и анализ» | Асимптотические оценки — глава 3 второго издания. Сортировки за линейное время — глава 8. Книга также рекомендована для красно-чёрных деревьев и B-деревьев. Во второй лекции повторно названа глава 8 для трёх сортировок и глава 12 для предстоящего разбора бинарных деревьев поиска. В третьей лекции повторно рекомендована глава 12 и предложено сверить направления поворотов по книге. В четвёртой и пятой лекциях рекомендована глава 13 для красно-чёрных деревьев, в том числе вставки и удаления. В восьмой лекции повторно рекомендована глава 18 для B-деревьев и глава 8 для выбора размера разряда radix sort. | [Лекция № 1, 31:00–41:20](lectures/lecture_01_retelling.md#reading); [Лекция № 2, 00:00–05:54](lectures/lecture_02_retelling.md#intro); [Лекция № 3, 07:16–09:45](lectures/lecture_03_retelling.md#reading), [53:41–60:06](lectures/lecture_03_retelling.md#rotate); [Лекция № 4, 1:28:31–1:28:44](lectures/lecture_04_retelling.md#rb-example); [Лекция № 5, 01:49–02:28](lectures/lecture_05_retelling.md#definition); [Лекция № 8, 1:02:30–1:05:02](lectures/lecture_08_retelling.md#bplus), [1:32:15–1:35:09](lectures/lecture_08_retelling.md#radix) |
| Дэн Гасфилд | Основной источник для строковых алгоритмов. | [Лекция № 1, 31:00–41:20](lectures/lecture_01_retelling.md#reading) |
| Дональд Кнут | Самостоятельное чтение по длинной арифметике и повторение АВЛ-деревьев. | [Лекция № 1, вводная часть](lectures/lecture_01_retelling.md#intro) и [рекомендации по литературе](lectures/lecture_01_retelling.md#reading) |
| Алгоритмическая вики и e-maxx | Дополнительные объяснения и примеры реализации. В шестой лекции вики ИТМО и e-maxx названы альтернативами англоязычной статье о декартовых деревьях. | [Лекция № 1, 31:00–41:20](lectures/lecture_01_retelling.md#reading); [Лекция № 6, 22:17–25:47](lectures/lecture_06_retelling.md#treap-reading) |
| Raimund Seidel, Cecilia R. Aragon. *Randomized Search Trees*. Algorithmica 16(4–5), 464–497, 1996. [Библиографическая запись](https://dblp.org/rec/journals/algorithmica/SeidelA96.html) | Оригинальная англоязычная статья о рандомизированных деревьях поиска, рекомендованная лектором. Первоначально проверена библиография; при ретроспективной сверке прочитаны § 2, § 3 (теорема 3.1) и вывод после леммы 4.8 в § 4.1. [Текст статьи](https://faculty.washington.edu/aragon/pubs/rst96.pdf). | [Лекция № 6, 22:17–25:47](lectures/lecture_06_retelling.md#treap-reading) |

## Издания для сверки

В таблице указаны доступные экземпляры и страницы по печатной нумерации. Наличие издания в таблице не означает, что все его главы прочитаны. Фактически проверенные места указываются отдельно. В пересказах и тематических главах ссылка на книгу указывает конкретное место, по которому проверено утверждение или восполнен шаг рассуждения.

| Издание | Где искать материал |
|---|---|
| Т. Кормен, Ч. Лейзерсон, Р. Ривест, К. Штайн. «Алгоритмы. Построение и анализ». 2-е изд., русский перевод, 2005 | Гл. 3 «Рост функций», с. 87. Гл. 8 «Сортировка за линейное время», с. 220. Гл. 13 «Красно-чёрные деревья», с. 336. Гл. 18 «B-деревья», с. 515. |
| Д. Гасфилд. «Строки, деревья и последовательности в алгоритмах». Русский перевод И. В. Романовского, 2003 | § 2.2 о поиске Бойера — Мура, с. 39. § 2.3 об алгоритме Кнута — Морриса — Пратта, с. 46. Гл. 5 о суффиксных деревьях, с. 119. |
| Д. Кнут. «Искусство программирования». Т. 2 «Получисленные алгоритмы». 3-е изд., русский перевод, 2001 | § 4.3 «Арифметика многократной точности» и § 4.3.1 «Классические алгоритмы» начинаются на с. 304. |
| D. E. Knuth. *The Art of Computer Programming*. Vol. 3, *Sorting and Searching*. 2nd ed., Addison-Wesley, 1998 | § 6.2.3 *Balanced Trees*, с. 458 и далее; при ретроспективной сверке проверены с. 459–464, теорема A и алгоритм A. [Доступный фрагмент](https://rebelsky.cs.grinnell.edu/Courses/CSC301/2021Fa/files/Knuth-Balanced-Trees.pdf). |
| T. H. Cormen, C. E. Leiserson, R. L. Rivest, C. Stein. *Introduction to Algorithms*. 3rd ed., MIT Press, 2009 | Самостоятельно выбранное для сверки издание: § 13.2 *Rotations*, с. 312–313, рис. 13.2; позднее проверены § 3.1, §§ 2.1–2.3, 8.1–8.4, глава 12 и §§ 13.1–13.4 ([текст](https://studylib.es/doc/9559333/thomas-h.-cormen--charles-e.-leiserson--ronald-l.-rivest-...)). |

## Дополнительные справочные материалы

- cppreference: [std::map::insert_or_assign](https://cppreference.com/cpp/container/map/insert_or_assign), [std::map::operator[]](https://en.cppreference.com/cpp/container/map/operator_at) — использованы для уточнения операции обновления значения в лекции № 3; не являются рекомендованными лектором источниками.

- [OpenDSA, Binary Search Trees, § 12.11.3](https://opendsa-server.cs.vt.edu/ODSA/Books/pubbook/odsa-all-0013bb43-a12f-4ab3-9b86-73b317f1e37e/fall-2024/Public_OpenDSA_F24/html/BST.html) — независимая сверка политики повторов.
- [J. Kärkkäinen, Radix Sort, алгоритм 3.15, с. 98](https://www.cs.helsinki.fi/juha.karkkainen/opetus/10s/spa/lecture06.pdf) — стоимость счётчиков MSD.
- [Ben Pfaff, GNU libavl 2.0.2, § 5.5.3](https://adtinfo.org/libavl.html/Deleting-an-AVL-Node-Step-3-_002d-Update.html) и [§ 5.5.4](https://adtinfo.org/libavl.html/Deleting-an-AVL-Node-Step-4-_002d-Rebalance.html) — восстановление АВЛ после удаления, с переводом знака баланса.
- [Algorithms for Competitive Programming, Treap, Split/Merge](https://cp-algorithms.com/data_structures/treap.html) — split и merge; другое условие равенства относительно лекции № 6, совпадающее с уточнением лекции № 7. На лекции № 7 дополнительно сверены разделы Insert, Erase, Implicit Treaps.
- [Отчёт ретроспективной сверки лекций 1–6](audit/lectures_01_06.md) — объём и ограничения.
- [Кормен и др., Introduction to Algorithms, 3rd ed., 2009, глава 18, § 18.1, с. 485–489](https://www.cs.mcgill.ca/~akroit/math/compsci/Cormen%20Introduction%20to%20Algorithms.pdf#page=509) — сверка мотивации и определения B-дерева для [лекции № 7](lectures/lecture_07_retelling.md#btree-definition); использована копия издания на сайте McGill. Алгоритмы и доказательство высоты ещё не переносились.
- [Кормен и др., 3-е изд., § 18.1, теорема 18.1; § 18.2, с. 489–497, упражнение 18.2-6, с. 499](https://www.cs.mcgill.ca/~akroit/math/compsci/Cormen%20Introduction%20to%20Algorithms.pdf#page=510) — лекция № 8: проверка высоты, поиска, расщепления и вставки, раздельные оценки CPU/I/O.
- [Кормен и др., 3-е изд., § 8.3, лемма 8.4, с. 199](https://studylib.es/doc/9559333/thomas-h.-cormen--charles-e.-leiserson--ronald-l.-rivest-...) — лекция № 8: выбор размера битовой группы.
- [OpenDSA, B-Trees, § 7.6](https://opendsa-server.cs.vt.edu/ODSA/Books/eu/cs330/spring-2025/EU-CS330/html/BTree.html) — страницы, ссылки на блоки, B+.
- [OpenDSA, Sequential Tree Representations, § 8.4](https://opendsa-server.cs.vt.edu/ODSA/Books/eu/cs330/spring-2025/Excelsior/html/SequentialRep.html) — структурные маркеры при сериализации бинарного дерева.
