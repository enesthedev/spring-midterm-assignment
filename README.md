<p align="right"><a href="https://github.com/enesthedev/spring-midterm-assignment/blob/master/README_TR.md" title="Bu sayfayı Türkçe olarak görüntüle" target="_blank"><img height="20" src="https://raw.githubusercontent.com/enesthedev/art/master/see-at-turkish.ico"/></a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
    <img src=".github/assets/logo.svg" alt="Spring Midterm Assignment logo" width="160">
  </picture>
</p>

<h1 align="center">Spring Boot Midterm Assignment</h1>

<p align="center">
  A small Spring Boot web service that solves six string, number and math tasks.
</p>

<p align="center">
  <a href="#cases">Cases</a> ·
  <a href="#endpoints">Endpoints</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#project-structure">Project structure</a>
</p>

Midterm assignment given by Serkan İŞLEYEN at Medipol University. Each case from the lecturer is a `GET` endpoint that returns JSON. The endpoints are documented and can be tried in Swagger UI, and the start page at `/` links to it.

## Cases

These are the cases given by the lecturer.

| Point | Case |
|---|---|
| 10 | Split the given sentence by space character and return list of words. |
| 10 | Return the longest word and word length in a sentence. |
| 10 | Reverse the given number and return new number with old number. |
| 35 | Construct a one-dimensional array of numbers with the given number of elements. Assign the elements of the array (1-9) randomly from numbers. Rotate each of the 3 sequences, by assigning the odd divisions to a 2nd row within this sequence, and the even teams to a 3rd row. |
| 10 | Return the volume of the cone, whose radius and height are given, with an accuracy of 2 digits after the comma. |
| 25 | Print the factorial values of the numbers up to (including i) given i (calculation with the 'recursion' method +5 points) to the factorial.txt file you will create, line by line. Return the result of the operation (successful / unsuccessful) and the address of the file. |

## Endpoints

| Case | Method and path | Parameters |
|---|---|---|
| Split a sentence | `GET /string/split` | `text`, optional `separator` (default: space) |
| Longest word | `GET /string/longest` | `text` |
| Reverse a number | `GET /number/reverse` | `number` |
| Random array split into odd and even numbers | `GET /math/array/create/random` | `number` (array length) |
| Cone volume | `GET /math/cone` | `r`, `h` |
| Factorials to a file | `GET /math/factorial` | `number` |

- Every response has a `message` and a `code` field (`200` on success, `500` on error).
- The factorial endpoint uses `BigInteger` values and writes them to `src/main/resources/static/faktoriyel.txt`, relative to the directory the app runs from. The response contains the status and the absolute file path.
- The cone volume is rounded half up to two decimal places.

## Requirements

| Tool | Version |
|---|---|
| JDK | 17 (set as `java.version` in `pom.xml`). JDK 21 fails to compile with the Lombok version that Spring Boot 2.7.5 brings. |
| Maven | Not needed, the Maven wrapper (`mvnw`) is included |
| Spring Boot | 2.7.5 |
| Swagger | Springfox 3.0.0 |
| Lombok | Managed by Spring Boot |

## Getting started

1. Clone the repository.
2. Start the app:

   ```bash
   ./mvnw spring-boot:run
   ```

   On Windows, use `mvnw.cmd` instead of `./mvnw`.

3. Open `http://localhost:8080/` for the start page, or `http://localhost:8080/swagger-ui/` to try the endpoints.

Other commands:

```bash
./mvnw test      # run the tests
./mvnw package   # build the jar into target/
```

## Project structure

```text
src/main/java/com/medipol/h5210017/midterm/
  config/        Swagger setup and the forward from / to index.html
  controller/    string, number and math endpoints
  model/         response models and the random array
  repository/    holds the factorial results
  service/       the logic for each case
  util/          string, math and file helpers, response constants
src/main/resources/static/index.html   start page with a link to Swagger UI
```
