import json
from pathlib import Path

DATA_FILE = Path("recipes.json")


def load_recipes():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (json.JSONDecodeError, OSError):
        print("Warning: Could not load recipes. Starting with an empty collection.")
        return []


def save_recipes(recipes):
    DATA_FILE.write_text(
        json.dumps(recipes, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )


def add_recipe(recipes):
    name = input("Recipe name: ").strip()
    if not name:
        print("Recipe name cannot be empty.")
        return

    category = input("Category (breakfast, lunch, dinner, dessert): ").strip()
    ingredients_text = input("Ingredients, separated by commas: ").strip()
    instructions = input("Cooking instructions: ").strip()

    ingredients = [
        item.strip()
        for item in ingredients_text.split(",")
        if item.strip()
    ]

    if not ingredients:
        print("Please provide at least one ingredient.")
        return

    if not instructions:
        print("Cooking instructions cannot be empty.")
        return

    recipe_id = max(
        (recipe.get("id", 0) for recipe in recipes),
        default=0
    ) + 1

    recipes.append({
        "id": recipe_id,
        "name": name,
        "category": category or "Uncategorized",
        "ingredients": ingredients,
        "instructions": instructions
    })

    save_recipes(recipes)
    print("Recipe saved successfully.")


def list_recipes(recipes):
    if not recipes:
        print("No recipes saved yet.")
        return

    for recipe in recipes:
        print(
            f"\n[{recipe.get('id')}] {recipe.get('name')} "
            f"({recipe.get('category', 'Uncategorized')})"
        )
        print("Ingredients:", ", ".join(recipe.get("ingredients", [])))


def search_recipes(recipes):
    keyword = input("Search recipe name: ").strip().lower()
    if not keyword:
        print("Please enter a search term.")
        return

    results = [
        recipe for recipe in recipes
        if keyword in recipe.get("name", "").lower()
    ]

    if not results:
        print("No matching recipes found.")
        return

    for recipe in results:
        print(f"\n{recipe['name']}")
        print("Category:", recipe.get("category", "Uncategorized"))
        print("Ingredients:", ", ".join(recipe.get("ingredients", [])))
        print("Instructions:", recipe.get("instructions", ""))


def search_by_ingredient(recipes):
    ingredient = input("Enter ingredient: ").strip().lower()
    if not ingredient:
        print("Please enter an ingredient.")
        return

    results = [
        recipe for recipe in recipes
        if any(
            ingredient in item.lower()
            for item in recipe.get("ingredients", [])
        )
    ]

    if not results:
        print("No recipes found with that ingredient.")
        return

    print("\nMatching recipes:")
    for recipe in results:
        print(f"- {recipe.get('name', 'Untitled')}")


def delete_recipe(recipes):
    list_recipes(recipes)

    try:
        recipe_id = int(input("\nEnter recipe ID to delete: "))
    except ValueError:
        print("Please enter a valid number.")
        return

    updated = [
        recipe for recipe in recipes
        if recipe.get("id") != recipe_id
    ]

    if len(updated) == len(recipes):
        print("Recipe not found.")
        return

    recipes[:] = updated
    save_recipes(recipes)
    print("Recipe deleted successfully.")


def main():
    recipes = load_recipes()

    while True:
        print("\n=== Recipe Organizer ===")
        print("1. Add recipe")
        print("2. List recipes")
        print("3. Search by recipe name")
        print("4. Search by ingredient")
        print("5. Delete recipe")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_recipe(recipes)
        elif choice == "2":
            list_recipes(recipes)
        elif choice == "3":
            search_recipes(recipes)
        elif choice == "4":
            search_by_ingredient(recipes)
        elif choice == "5":
            delete_recipe(recipes)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
