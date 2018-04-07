**RORI** emotions uses the *Shaver et al. (2001)* system.

# Primary emotions

Primary emotions are stored into `rori.db` and are:
+ Love
+ Joy
+ Surprise
+ Anger
+ Sadness
+ Fear
And will be under the form of an integer between 0 and 100.

# Combinations

These six emotions can be combinated in any modules to form a full spectrum of emotions:
https://en.wikipedia.org/wiki/Contrasting_and_categorization_of_emotions#Parrott's_emotions_by_groups

## Combinations

![](http://a54.idata.over-blog.com/0/41/63/86/making3.jpg)  
Source: *Scott Mc Cloud, Making Comics*

## Implementation details

**RORI**'s emotions handle multi-users. So, for each person using **RORI**, emotions must be containerized. Emotions are stored in the emotions table in `rori.db` with this following schema:
```sql
CREATE TABLE emotions (
                username    TEXT PRIMARY KEY,
                love        INTEGER,
                joy         INTEGER,
                surprise    INTEGER,
                anger       INTEGER,
                sadness     INTEGER,
                fear        INTEGER
                );
```
where username is the linked user with these emotions (anonymous user got dedicated emotions).

## In modules

Modules can modify the behavior of **RORI** and emotions. For this, the `rori` library has the `EmotionsManager` class in `utils.py`, with the following methods:

```python
def get_emotions(self, ring_id)
```
which return the tuple `(love, joy, surprise, anger, sadness, fear)` linked to a user where all variables are integer between `0 and 100`.

```python
def go_to_emotion(self, ring_id, love = None, joy = None, surprise = None, anger = None, sadness = None, fear = None, delta = 1)
```
to modify emotions to go to a certain level of emotions for defined variables by moving with a delta. For example:

```python
EmotionsManager().go_to_emotion(ring_id=interaction.author_ring_id, delta=2, joy=60, sadness=20)
```

if current emotions are `(30, 59, 0, 10, 33, 0)` the result will be `(30, 60, 0, 10, 31, 0)`