Responsibility: Damandeep Singh Bawa

## Details

When using UnevaluatedExpr, is_commutative is set to None. This causes it to be perceived as False in a few of the cases, leading to un simplified expressions where we can do better.

For example 1/UnevaluatedExpr(sqrt(pi))) is printed as (sqrt(pi))**(-1) but something like 1/sqrt(pi) would be much easier for eyes to parse.

## Proposed Solutions

This issue is stemming from python's implicit conversion of None to False when requiring a boolean. We can take two approaches to this:

Make sure UnevaluatedExpr.is_commutative is always a boolean, or through an error if not.
Have implicit understanding that UnevaluatedExpr.is_commutative being None counts as False and thus it must be explicitly set True whenever required.
Check for UnevaluatedExpr.is_commutative as being True or False explicitly rather than using implicit. So, instead of following
```
if object.is_commutative:
    objejct.commute()
```
use bellow syntax
```
if object.is_commutative is not False: # Or 'is True'
    objejct.commute()
```
This is a design decision between these three alternatives as each has their own pros and cons. According to issue sympy#19435 the community will prefer third option. 

## Implementation

So, it is best to convert all calls to is_commutative accordingly in pretty.py which handles prettying the output. We can use get all references and browse to pretty.py file in Vscode to see all places UnevaluatedExpr.is_commutative is being used. There are only two such instances in PrettyPrinter._print_Mul and PrettyPrinter._print_Pow methods. In hindsight, I should have tried using ctrl+F first since I had to browse through a lot of results otherwise. 

## Tests

The tests included in ./sympy/printing folder cover both methods so they will be used for testing. There 1012 passing tests with each enumerating almost all interactions which might occur.