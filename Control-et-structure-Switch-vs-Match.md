# match   
**(PHP 8)**   

The match expression branches evaluation based on an identity check of a value. Similarly to a switch statement, a match expression has a subject expression that is compared against multiple alternatives. Unlike switch, it will evaluate to a value much like ternary expressions. Unlike switch, the comparison is an identity check (===) rather than a weak equality check (==). Match expressions are available as of PHP 8.0.0.

Exemple #1 Structure of a match expression   

<?php   
$return_value = match (subject_expression) {
    single_conditional_expression => return_expression,
    conditional_expression1, conditional_expression2 => return_expression,
};
?>   
**Exemple #2 Basic match usage**   

<?php   
$food = 'cake';   

$return_value = match ($food) {   
    'apple' => 'This food is an apple',   
    'bar' => 'This food is a bar',   
    'cake' => 'This food is a cake',   
};   

var_dump($return_value);   
?>   
L'exemple ci-dessus va afficher :       

string(19) "This food is a cake"