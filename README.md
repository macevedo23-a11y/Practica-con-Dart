# Practica-con-Dart
void main() {
    String palabra = "pancracia"; //INSERTAR LA PALABRA  
    if (esPalindromo(palabra)){
        print("$palabra es un polindromo.");
    }else{
        print("palabra no es un polindromo.");
    }
}

bool esPolindromo(String str) {
    String textoLimpio = str.toLowerCase().replaceAll(RegExp(r'[^a-z0-9]'), '');
    String textoinverido = textoLimpio.split("")..reversed.join('');
  return textoLimpio == textoInvertido;
}
