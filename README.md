#include <iostream>
using namespace std;
int main(){
    int alunos;
    cout << "insira o numero de alunos:" << endl;
    cin >> alunos;

    char conceitos[alunos];
    cout << "insira os conceitos de cada aluno:" << endl;
    for(int i = 0;i<alunos;i++){
        cin >> conceitos[i];
    }
    cout << "digite os conceitos:" << endl;
    for(int i = alunos - 1; i >= 0;i--){
        cout << conceitos[i] << endl;
    }
    return 0;
}
