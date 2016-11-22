# ROV Control Style Guide

## Содержание:

  1. [Header files](#header-files)
  1. [Scoping](#scoping)
  1. [Classes](#classes)
  1. [Functions](#functions)
  1. [Other C++ Features](#other-c-features)
  1. [Naming](#naming)
  1. [Comments](#comments)
  1. [Formatting](#formatting)

## Goals of the Style Guide

//TODO

## Header files

### The #define guard

Каждый *.h файл должен содержать #define guards.

Чтобы гарантировать уникальность, названия должны базироваться на полном пути в дереве проекта.

Пример:

+ `foo/bar/baz.h`

    ```c++
    #ifndef FOO_BAR_BAZ_H_
    #define FOO_BAR_BAZ_H_
 
    ...

    #endif  // FOO_BAR_BAZ_H_
    ```
    
## Scoping

//TODO

## Classes

//TODO

## Functions

//TODO

## Other C++ Features

//TODO

## Naming

//TODO

## Comments

//TODO

## Formatting

//TODO