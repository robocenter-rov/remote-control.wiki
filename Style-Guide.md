# ROV Control Style Guide

## Содержание:

  1. [Header files](#header-files)

## Header files

### The #define guard

Каждый *.h файл должен содержать #define guards.

Чтобы гарантировать уникальность, названия должны базироваться на полном пути в дереве проекта.

Пример:

+ `foo/src/bar/baz.h`

    ```c++
    #ifndef FOO_BAR_BAZ_H_
    #define FOO_BAR_BAZ_H_
 
    ...

    #endif  // FOO_BAR_BAZ_H_
    ```
    
    