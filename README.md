// Questao 4 slide pilhas
public class Pilha {
    private int[] elementos;
    private int topo;
    private int capacidade;

    public Pilha(int capacidade) {
        this.capacidade = capacidade;
        elementos = new int[capacidade];
        topo = -1;
    }
    public void push(int valor) {
        if (topo == capacidade - 1) {
            System.out.println("Pilha cheia! Não é possível adicionar o elemento.");
        } else {
            topo++;
            elementos[topo] = valor;
        }
    }

    public int pop() {
        if (isEmpty()) {
            System.out.println("Pilha vazia! Não há elemento para remover.");
            return -1;
        } else {
            int valor = elementos[topo];
            topo--;
            return valor;
        }
    }

    public int peek() {
        if (isEmpty()) {
            System.out.println("Pilha vazia! Não há elemento para exibir.");
            return -1;
        } else {
            return elementos[topo];
        }
    }

    public boolean isEmpty() {
        return topo == -1;
    }

    public static void main(String[] args) {
        Pilha pilha = new Pilha(5);

        pilha.push(10);
        pilha.push(20);
        pilha.push(30);

        System.out.println("Elemento no topo: " + pilha.peek());

        while (!pilha.isEmpty()) {
            System.out.println("Removendo elemento: " + pilha.pop());
        }
    }
}
