## HTML Contents
1. [Doctype](#Doctype)
2. [Id/Class naming](#Id/Class naming)
3. [Comments](#Comments)
4. [Whitespace](#Whitespace)
5. [Quotes](#Quotes)

## CSS Contents
1. [Whitespace]
2. [Color]

## Doctype
**Html5 style**
 ```html
//good
<!Doctype html>

//bad
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
 ```

## Id/Class naming

**single dash(-)**
```
//good
<div id='main-container'>

<button class="update-category-btn">

//bad
<div id="mainContainer"> // camel case
```

## Comments
include나 헷갈릴 부분은 코멘트를 남겨주세요
```
<!-- 상단 navigator -->
<%@ include file="./commons/_topNav.jsp"%>
<!-- 브랜드/제품 검색바 -->
<%@ include file="./commons/_search.jsp"%>
```
## Whitespace
```
//good
<div id="main-container">

//bad
<div id = "main-container">
```
## Quotes

** html태그 내에서는 doble quote("") 사용 **
```
//good
<div id="item-container" class="wrap content">

//bad
<div id='item-container' class='wrap content'>
```