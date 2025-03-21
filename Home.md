Welcome to the 7-stydy-group wiki!

```c
#include <iostream>
#include <vector>

using namespace std;

void decimalToBinary(int decimal) {
    if (decimal == 0) {
        cout << "0" << endl;
        return;
    }

    vector<int> binary;

    while (decimal > 0) {
        binary.push_back(decimal % 2);
        decimal /= 2;
    }

    cout << "2진수: ";
    for (int i = binary.size() - 1; i >= 0; i--) {
        cout << binary[i];
    }
    cout << endl;
}

int binaryToDecimal(string binaryStr) {
    int decimal = 0;

    for (char bit : binaryStr) {
        decimal = decimal * 2 + (bit - '0');
    }

    return decimal;
}

int
    if (choice == 1) {
        int decimal;
        cout << "10진수 입력: ";
        cin >> decimal;
        decimalToBinary(decimal);
    }
    else if (choice == 2) {
        string binary;
        cout << "2진수 입력: ";
        cin >> binary;
        cout << "10진수: " << binaryToDecimal(binary) << endl;
    }
    else {
        cout << "잘못된 입력입니다." << endl;
    }

    return 0;
}
 main() {
    int choice;
    cout << "1. 10진수를 2진수로 변환\n";
    cout << "2. 2진수를 10진수로 변환\n";
    cout << "선택: ";
    cin >> choice;

    if (choice == 1) {
        int decimal;
        cout << "10진수 입력: ";
        cin >> decimal;
        decimalToBinary(decimal);
    }
    else if (choice == 2) {
        string binary;
        cout << "2진수 입력: ";
        cin >> binary;
        cout << "10진수: " << binaryToDecimal(binary) << endl;
    }
    else {
        cout << "잘못된 입력입니다." << endl;
    }

    return 0;
}
