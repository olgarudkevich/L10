<img width="974" height="101" alt="image" src="https://github.com/user-attachments/assets/eb660073-12f8-442d-b6d9-32da643fb564" />
 
# Завдання А
## Алгоритм програми
Створити список цілих чисел (std::forward_list<int>) і вивести його початкові елементи у listBox1.
Пройти список ітераторами й видалити всі елементи, кратні 3 (*curr % 3 == 0), через erase_after.
Пройти оновлений список і після кожної пари сусідніх однакових елементів (*it == *nextIt) вставити 88 через insert_after.
Вивести змінений список у listBox2.
## Код
```
private: System::Void button1_Click(System::Object^ sender, System::EventArgs^ e) {
	std::forward_list<int> list = { 4, 4, 9, 7, 7, 7, 12, 5, 5, 2 };

	listBox1->Items->Clear();
	for (int x : list) {
		listBox1->Items->Add(x.ToString());
	}

	auto prev = list.before_begin();
	auto curr = list.begin();
	while (curr != list.end()) {
		if (*curr % 3 == 0) {
			curr = list.erase_after(prev);
		}
		else {
			prev = curr;
			++curr;
		}
	}

	auto it = list.begin();
	while (it != list.end()) {
		auto nextIt = std::next(it);
		if (nextIt != list.end() && *it == *nextIt) {
			it = list.insert_after(nextIt, 88);
			++it;
		}
		else {
			++it;
		}
	}

	listBox2->Items->Clear();
	for (int x : list) {
		listBox2->Items->Add(x.ToString());
	}
}
```
<img width="974" height="644" alt="image" src="https://github.com/user-attachments/assets/2658f411-497c-45af-8864-c1442183d1dc" />

# Завдання Б
## Алгоритм програми
Створити список вартостей покупок (std::forward_list<double>) і вивести його у listBox3.
Пройти список ітераторами й видалити всі значення, менші за 10 (*curr < 10.0), через erase_after.
Вивести залишок списку у listBox4.
## Код
```
private: System::Void button2_Click(System::Object^ sender, System::EventArgs^ e) {
	std::forward_list<double> purchases = { 25.5, 4.0, 120.0, 9.9, 10.0, 3.5, 48.0, 8.2 };

	listBox3->Items->Clear();
	for (double price : purchases) {
		listBox3->Items->Add(price.ToString());
	}

	auto prev = purchases.before_begin();
	auto curr = purchases.begin();
	while (curr != purchases.end()) {
		if (*curr < 10.0) {
			curr = purchases.erase_after(prev);
		}
		else {
			prev = curr;
			++curr;
		}
	}

	listBox4->Items->Clear();
	for (double price : purchases) {
		listBox4->Items->Add(price.ToString());
	}
}
```
<img width="974" height="649" alt="image" src="https://github.com/user-attachments/assets/2b00087a-a69b-480a-bcb5-18266d826a7a" />

# Висновок.
Під час виконання роботи реалізовано графічний інтерфейс у Windows Forms із двома вкладками (TabControl) та опрацьовано роботу з однозв'язним списком std::forward_list і його ітераторами у C++/CLI. Для завдання А (варіант 12) виконано видалення чисел, кратних 3, та вставку 88 після кожної пари однакових елементів, а для завдання Б («Покупки») — фільтрацію списку вартостей із видаленням елементів, менших за 10.
