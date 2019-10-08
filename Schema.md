Welcome to the Quizit wiki!

## Users
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr>
  <tr>
    <td class="tg-yw4l">username</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null, indexed, unique</td>
  </tr>
 <tr>
    <td class="tg-yw4l">email</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null, indexed, unique</td>
  </tr>
 <tr>
    <td class="tg-yw4l">user_type</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">password_digest</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">session_token</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null, indexed, unique</td>
  </tr>
<tr>
    <td class="tg-yw4l">created_at</td>
    <td class="tg-yw4l">datetime</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<tr>
    <td class="tg-yw4l">updated_at</td>
    <td class="tg-yw4l">datetime</td>
    <td class="tg-yw4l">not_null</td>
  </tr>


</table>

* index on username, unique: true
* index on email, unique: true 
* index on session_token, unique: true

## Quizzes
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr>
  <tr>
    <td class="tg-yw4l">author_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, indexed, unique</td>
  </tr>
 <tr>
    <td class="tg-yw4l">name</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">subject</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">optional</td>
  </tr>
 <tr>
    <td class="tg-yw4l">image_url</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">optional</td>
  </tr>
 <tr>
    <td class="tg-yw4l">grade</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">optional</td>
  </tr>
 <tr>
    <td class="tg-yw4l">public</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<table/>

* author_id references users

## Questions
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr>
  <tr>
    <td class="tg-yw4l">quiz_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">body</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">has_correct_answer</td>
    <td class="tg-yw4l">boolean</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">time_allotted</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">image_url</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">optional</td>
  </tr>
 <tr>
    <td class="tg-yw4l">question_type</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<tr>
    <td class="tg-yw4l">answer_1</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<tr>
    <td class="tg-yw4l">answer_2</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<tr>
    <td class="tg-yw4l">answer_3</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">optional</td>
  </tr>
<tr>
    <td class="tg-yw4l">answer_4</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">optional</td>
  </tr>
<tr>
    <td class="tg-yw4l">answer_5</td>
    <td class="tg-yw4l">string</td>
    <td class="tg-yw4l">optional</td>
  </tr>
<tr>
    <td class="tg-yw4l">correct_answer</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">optional</td>
  </tr>
 <table/>

* quiz_id references quizzes

## Likes
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
 <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr>
 <tr>
    <td class="tg-yw4l">user_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">quiz_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<table/>

## Question Resonses
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Column Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Details</b></th>
  </tr>
 <tr>
    <td class="tg-yw4l">id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null, primary_key</td>
  </tr>
 <tr>
    <td class="tg-yw4l">user_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
 <tr>
    <td class="tg-yw4l">question_id</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<tr>
    <td class="tg-yw4l">response</td>
    <td class="tg-yw4l">integer</td>
    <td class="tg-yw4l">not_null</td>
  </tr>
<table/>