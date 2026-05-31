# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 언어 지침

모든 응답, 결과값, 설명은 반드시 **한국어**로 작성한다. 코드 주석, 변수명, 파일명 등 코드 자체는 예외이나, 사용자에게 전달하는 모든 텍스트는 한글로 한다.

## Project Overview

This is a static front-end project consisting of standalone HTML files. No build tools, package managers, or frameworks are used — each file runs directly in a browser.

## Current Files

- `calculator.html` — 3D-styled calculator web app (single-file: HTML + CSS + JS)

## Architecture

All projects in this folder are **single-file HTML** (inline `<style>` and `<script>`), requiring no server or build step. Open any `.html` file directly in a browser to run it.

## Design Conventions

- **3D aesthetic**: buttons use layered `box-shadow` for depth, `translateY` on `:active` for press feedback, and `rotateX`/`rotateY` on the `.scene` wrapper for a tilted perspective.
- **Color palette**: dark navy/indigo backgrounds (`#1a1a30`), purple operators, red equals, amber utility buttons, blue-tinted numerals.
- **No external dependencies**: all styling and logic is self-contained.

## Adding New Projects

Create a new `.html` file in this folder. Follow the single-file pattern — keep `<style>` in `<head>` and `<script>` before `</body>`.
