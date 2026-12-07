# Resource access log: one ADT, two implementations

A Java console program that loads a log of who consulted which learning resource and when, and
answers questions about it from a menu. The same set of operations is written as an interface and
implemented twice: **on a growable array and on a singly linked list**.

University project for Metodologia de la Programació, Universitat Rovira i Virgili.

## Features

Each record in `LlistaPersones.txt` is `date;alias;resource`, with resources numbered 0 to 5
(100 records in the sample file). From the menu you can:

1. Add a record.
2. Reset the query count of a resource.
3. Subtract a resource's queries on a given date from its count.
4. List the records for a resource.
5. List the records for a resource on a given date.
6. Show the most consulted resource.
7. Show which resources an alias has consulted.
8. Check whether an alias has consulted a resource.

Options 2 and 3 change the per-resource counters (`numConsultesPerRecurs`); the records
themselves stay in the list.

## How it works

```
Aplicacio/UsaLlistaPersones     ──▶ Dades/TADGrupPersones     ◀── Dades/LlistaPersones (array)
Aplicacio/UsaLlistaPersonesDin  ──▶ DadesDin/TADGrupPersonesDin ◀── DadesDin/LlistaNodes (linked list of Node)
                                            both store Dades/Persona(data, alies, recurs)
```

1. The program reads the first 100 lines of `LlistaPersones.txt` and splits each one on `;`.
2. Each line becomes a `Persona`, added to the list, and the counter of its resource goes up.
3. A menu loop maps options 1 to 8 to the ADT methods; 9 exits.

## Design decisions and what I learned

**Interface per implementation.** `TADGrupPersones` and `TADGrupPersonesDin` declare the same
operations (add, delete by resource, delete by date, filter, most consulted, resources per alias);
they differ only where the storage leaks through (`afegir` takes a next `Node`, and the filters
return a `Node` instead of a `LlistaPersones`). That keeps the two menu programs almost identical.

**Array vs linked list.** `LlistaPersones` copies its `Persona[]` into a larger array on each
`afegir`, and its filters build a new `LlistaPersones` with the matching records. `LlistaNodes`
appends by walking to the last `Node`, so each insertion is O(n); a tail pointer would make it
O(1).

**Defensive copies.** In the array version, `Persona.copia()` is used whenever a record goes into
a list, so a filtered result never shares objects with the original.

## Known issues

- The linked-list version is unfinished: options 7 and 8 are empty, option 3 loops forever
  (`while (...);` in `LlistaNodes.eliminarPerData`), and option 4 prints a `Node` reference
  instead of the records.
- In the array version, option 7 checks a fixed alias instead of asking for one, and option 6
  indexes the six counters with the record count, which throws once there are more than six records.

## Run it locally

Needs a JDK. Run from the repo root, where `LlistaPersones.txt` lives:

```
javac -d bin src/Dades/*.java src/DadesDin/*.java src/Aplicacio/*.java
java -cp bin Aplicacio.UsaLlistaPersones       # array version
java -cp bin Aplicacio.UsaLlistaPersonesDin    # linked-list version
```

## Project structure

```
src/Aplicacio/   the two console programs (menu, file loading)
src/Dades/       Persona, the array ADT and its interface, and a Data (date) class
src/DadesDin/    Node, the linked-list ADT and its interface
LlistaPersones.txt   sample log
```
