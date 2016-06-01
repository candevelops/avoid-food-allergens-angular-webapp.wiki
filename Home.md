<!DOCTYPE html>
<html>
<head>
    <title>Allergy-Friendly Recipes - Customized Meal Plans - Avoid Food Allergens</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
	<meta charset="utf-8" />
</head>
<script src="Scripts/angular.js"></script>
<script>
    function Recipe($scope) {
        $scope.RecipeTitle = "Chocolate Pumpkin Muffin";
    }
    var myApp = angular.module("myApp", []);
    myApp.controller("Recipeobj", Recipe);
</script>

<body ng-app="myApp">
    <div id="RecipeSearch" ng-controller="Recipeobj">
        Input: <input ng-model="RecipeTitle" type="text" id="RecipeTitle" />
        <div id="divRecipeTitle">{{RecipeTitle}}</div>
    </div>

</body>
</html>
