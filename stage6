# Write your code here
class CoffeeMachine:
    def __init__(self):
        self.enough_resources = None
        self.input_str = None
        self.TYPES_of_INTERNAL_STATE = ['main', 'buy', 'fill', 'take', 'remaining', 'exit']
        self.current_state = 'main'
        self.water = 400
        self.milk = 540
        self.beans = 120
        self.cups = 9
        self.money = 550
        self.resources_units = ['ml of water', 'ml of milk', 'g of coffee beans', 'disposable cups', 'of money']
        self.resources = ['water', 'milk', 'coffee beans', 'disposable cups', 'money']
        self.receipt = [[-250, -0, -16, -1, 4], [-350, -75, -20, -1, 7], [-200, -100, -12, -1, 6]]
        self.type_of_coffe_str = []
        self.type_of_coffe = 0

    def process_input(self, input_str):
        self.input_str = input_str
        # print(f'input_string: {self.input_str}')
        # print(f'current status: {self.current_state}')

        if self.current_state == 'main' and self.input_str == 'exit':
            self.current_state = 'exit'

        if self.current_state == 'main' and self.input_str == 'buy':
            self.current_state = 'buy'
            print('What do you want to buy? 1 - espresso, 2 - latte, 3 - cappuccino:')

        if self.current_state == 'buy' and (self.input_str == '1' or self.input_str == '2' or self.input_str == '3'):
            # print('buying')
            self.type_of_coffe = int(input_str)
            self.enough_resources = True
            for i in range(len(self.resources) - 1):
                if coffe_machine.check_resources(self.resources[i]) < -1 * self.receipt[self.type_of_coffe - 1][i]:
                    print(f'Sorry, not enough {self.resources[i]}!')
                    self.enough_resources = False
                    break
            if self.enough_resources:
                print('I have enough resources, making you a coffee!')
                coffe_machine.buy(self.type_of_coffe)
            # self.current_state = 'remaining'
            self.current_state = 'main'
            self.input_str = None

        if self.current_state == 'buy' and self.input_str == 'back':
            self.current_state = 'main'
            self.input_str = None

        if self.current_state == 'main' and self.input_str == 'fill' :
            print()
            for i in range(len(self.resources) - 1):
                print(f'Write how much {self.resources[i]} you want to add:')
                coffe_machine.fill(self.resources[i], int(input()))
            # self.current_state = 'remaining'
            self.current_state = 'main'
            self.input_str = None

        if self.current_state == 'main' and self.input_str == 'take':
            print(f'I gave you ${self.money}')
            coffe_machine.take()
            # self.current_state = 'remaining'
            self.current_state = 'main'
            self.input_str = None

        if (self.current_state == 'main' and self.input_str == 'remaining') or self.current_state == 'remaining':
            print()
            print('The coffee machine has:')
            for i in range(len(self.resources) - 1):
                print(f'{coffe_machine.check_resources(self.resources[i])} {self.resources_units[i]}')
            print(f'${coffe_machine.check_resources(self.resources[4])} {self.resources_units[4]}')
            self.current_state = 'main'
            self.input_str = None

        if self.current_state == 'main' and self.input_str is None:
            print('Write action (buy, fill, take, remaining, exit):')


    def check_resources(self, resource):
        self.resource = resource
        if self.resource == 'water':
            return self.water
        if self.resource == 'milk':
            return self.milk
        if self.resource == 'coffee beans':
            return self.beans
        if self.resource == 'disposable cups':
            return self.cups
        if self.resource == 'money':
            return self.money


    def fill(self, resource, quantity):
        self.resource = resource
        self.quantity = quantity
        if self.resource == 'water':
            self.water += self.quantity
        if self.resource == 'milk':
            self.milk += self.quantity
        if self.resource == 'coffee beans':
            self.beans += self.quantity
        if self.resource == 'disposable cups':
            self.cups += self.quantity
        if self.resource == 'money':
            self.money += self.quantity


    def take(self):
        self.money = 0


    def buy(self, type_of_coffe):
        self.type_of_coffe = type_of_coffe
        for i in range(len(self.resources)):
            coffe_machine.fill(self.resources[i], self.receipt[type_of_coffe - 1][i])

if __name__ == '__main__':
    coffe_machine = CoffeeMachine()
    wejscie = None
    coffe_machine.process_input(wejscie)
    while coffe_machine.current_state != 'exit':
        wejscie = input()
        coffe_machine.process_input(wejscie)

