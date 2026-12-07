# first-project-
having four features of credit, debit, transaction and watching history of transactions 

#include <stdio.h>
#include <string.h>

/* 100 numbers of owner's info can be stored*/
struct account
{
    char name[20];
    char accn[18];
    char iffsc_code[10];
    char contactno[11];
    int balance;
    char upi_id[20];
    struct
    {
        char pin[9];
    } p;
} owner[100];

/* 1 person can be stored transaction history and there are 100 owners*/
struct history
{
    char sender_accn[18];
    char reciever_accn[18];
    char sender_upi_id[18];
    char reciever_upi_id[18];
    int money;
} history[100][100];

/* printing bank account detail including
name , account number, upi id and balance of the account */
void bank_details(int id)
{
    printf("\n--------------------------\n");
    printf("\n#Name: %s\n#Account number: %s\n#UPI id : %s\n******BALANCE: %d\n", owner[id].name, owner[id].accn, owner[id].upi_id, owner[id].balance);
    printf("\n--------------------------\n");
}

/* encryption technique of hill cipher
Pass both the input string and an empty array to store the ciphertext(encrypted text)*/
// Global Keys and Initialization Vector
int key[2][2] = {{2, 3}, {1, 2}};
int inv_key[2][2] = {{2, 72}, {74, 2}};
int iv[2] = {14, 42}; // The "Chain Starter"

void cipher_extended_encryption(char pin[], char encrypted[])
{
    int len = strlen(pin);
    int prev[2] = {iv[0], iv[1]}; // Start chaining with IV
    int index = 0;

    for (int i = 0; i < len; i += 2)
    {
        int x[2];
        int y[2];
        int chain[2]; // Holds the chained values

        // 1. Setup the x array (plaintext block)
        x[0] = pin[i] - 48;

        if (i + 1 < len)
        {
            x[1] = pin[i + 1] - 48;
        }
        else
        {
            x[1] = 0; // Padding
        }

        // 2. THE CHAINING STEP: Add previous block to x before matrix math
        chain[0] = (x[0] + prev[0]) % 75;
        chain[1] = (x[1] + prev[1]) % 75;

        // 3. Matrix Multiplication using your exact loops (multiplying by 'chain' instead of 'x')
        for (int r = 0; r < 2; r++)
        {
            y[r] = 0;
            for (int p = 0; p < 2; p++)
            {
                y[r] += key[r][p] * chain[p];
            }

            y[r] = y[r] % 75;

            if (y[r] < 0)
            {
                y[r] += 75;
            }
        }

        // 4. Save current y block to chain into the next round
        prev[0] = y[0];
        prev[1] = y[1];

        // 5. Store in encrypted string
        encrypted[index] = y[0] + 48;
        index++;

        encrypted[index] = y[1] + 48;
        index++;
    }
    encrypted[index] = '\0';
}

/*checking the pin the used entered whether it is coorect or not.
A person have only 3 chance to enter pin. */
int pin_check(int id)
{
    int i = 0;
    char pin[11];

    while (i <= 2)
    {
        printf("\n--------------------------\n");

        printf("Enter PIN : ");
        scanf("%s", &pin);

        int j = 0;
        while (pin[j] != '\0')
        {
            if (pin[j] <= '9' && pin[j] >= '0')
            {
                j++;
            }
            else
            {
                printf("Entered invalid input integer....");
                printf("\n--------------------------\n");
                i++;
                break;
            }
        }

        char z[9] = "z", A[9] = "A";
        strcat(z, pin);

        strcat(z, A);

        char encrypted[9];
        cipher_extended_encryption(z, encrypted);

        if ((strcmp(owner[id].p.pin, encrypted)) != 0)
        {
            printf("\n--------------------------\n");
            printf("Ivalid PIN!!!");
            i++;

            if (i == 2)
            {
                printf("Last Attemopt");
            }

            if (i == 3)
            {
                printf("Attempt Finished!!!");
                printf("\n--------------------------\n");
            }
        }
        else
        {
            printf("\n--------------------------\n");
            printf("\nPIN matched successfully\n");
            return 1;
        }
    }
    return 0;
}

/*checkimg account info and goes for pin check */
int account_check()
{
    printf("\n--------------------------\n");

    char accountno[13];
    printf("enter your account number:");
    scanf("%s", accountno);

    int i = 0;
    while (true)
    {
        if ((strcmp(owner[i].accn, "\0") == 0))
        {
            printf("\n--------------------------\n");
            printf("Account number not found!!!");
            printf("\n--------------------------\n");
            return 0;
        }

        if ((strcmp(owner[i].accn, accountno) != 0))
        {
            i++;
        }
        else
        {
            int p;
            p = pin_check(i);

            if (p == 1)
            {
                bank_details(i);
            }
            else
            {
                return 0;
            }
            return i + 1;
        }
    }
}

/* it is differnt because of it id is not checking
for the pin of recivers account number.
directly check whether the account exist or not.*/
int reviever_account_check()
{
    printf("\n--------------------------\n");

    char accountno[13];
    printf("enter account number:");
    scanf("%s", accountno);

    int i = 0;
    while (true)
    {
        if ((strcmp(owner[i].accn, "\0") == 0))
        {
            printf("\n--------------------------\n");
            printf("Account number not found!!!");
            printf("\n--------------------------\n");
            return 0;
        }

        if ((strcmp(owner[i].accn, accountno) != 0))
        {
            i++;
        }
        else
        {
            return i + 1;
        }
    }
}

/*saving history int struct history by checking which place is empty
for storing info of the person at there defined index AND
also store the reciever history in the history struct */
int save_history(int i, int j, int amount)
{
    int d = 0;
    while (d <= 100)
    {
        if ((strcmp(history[i][d].sender_accn, "\0") != 0))
        {
            d++;
        }
        else
        {
            /*sender history stored */
            strcpy(history[i][d].reciever_accn, owner[j].accn);

            strcpy(history[i][d].sender_accn, owner[i].accn);

            strcpy(history[i][d].sender_upi_id, owner[i].upi_id);

            strcpy(history[i][d].reciever_upi_id, owner[j].upi_id);

            history[i][d].money = amount;

            /*reciever history stored */
            strcpy(history[j][d].reciever_accn, owner[j].accn);

            strcpy(history[j][d].sender_accn, owner[i].accn);

            strcpy(history[j][d].sender_upi_id, owner[i].upi_id);

            strcpy(history[j][d].reciever_upi_id, owner[j].upi_id);

            history[j][d].money = amount;

            return 1;
        }
    }
    return 0;
}

/*take amount wants to deposit and goes for the pin check.
If corret then add amouunt in balance of the person.
If not then return the balce without any operation*/
int credit(int i)
{
    int amount;
    printf("\nEnter the amount you wants you credit(deposit): ");
    scanf("%d", &amount);

    int p;
    p = pin_check(i);

    if (p != 1)
    {
        printf("\nInvalid PIN!!!\n");
        printf("\n--------------------------\n");
        return owner[i].balance;
    }
    else
    {
        save_history(i, i, amount);
        printf("\n--------------------------\n");
        printf("\nAmount credit succesfully");
        printf("\n--------------------------\n");
        return amount + owner[i].balance;
    }
}

/*take amount wants to get and goes for the pin check.
If corret then reduce amouunt in balance of the person.
If not then return the balce without any operation*/
int debit(int i)
{
    int amount;
    printf("Enter the amount you wants you debit (withdrawal): ");
    scanf("%d", &amount);

    int p;
    p = pin_check(i);

    if (p != 1)
    {
        printf("\nInvalid PIN!!!\n");
        printf("\n--------------------------\n");
        return owner[i].balance;
    }
    else
    {
        if ((owner[i].balance - amount) < 1000)
        {
            printf("\n--------------------------\n");
            printf("\nThe balance is insufficient for the specific withdrawal\n");
            printf("\n--------------------------\n");
            return owner[i].balance;
        }

        save_history(i, i, amount);

        printf("\n--------------------------\n");
        printf("Amount debit succesfully");
        printf("\n--------------------------\n");
        return owner[i].balance - amount;
    }
}

/*it is for upi function
1stly : check whether upi exist or not.
2ndly : check for pin*/
int upi_sender()
{
    printf("\n--------------------------\n");

    char upi[15];
    printf("Enter the UPI id : ");
    scanf("%s", &upi);

    int i = 0;
    while (true)
    {
        if ((strcmp(owner[i].upi_id, "\0") == 0))
        {
            printf("Invalid UPI!!!");
            return 0;
        }

        if ((strcmp(owner[i].upi_id, upi) != 0))
        {
            i++;
        }
        else
        {
            int p;
            p = pin_check(i);

            if (p == 1)
            {
                bank_details(i);
            }
            else
            {
                return 0;
            }
            return i + 1;
        }
    }
}

/*it is for upi function
1stly : check whether upi exist or not.
Not check for pin. checks only whether
reciever upi exist or not */
int upi_receiver()
{
    printf("\n--------------------------\n");

    char upi[15];
    printf("Enter the UPI id : ");
    scanf("%s", &upi);

    int i = 0;
    while (true)
    {
        if ((strcmp(owner[i].upi_id, "\0") == 0))
        {
            printf("Invalid UPI!!!");
            return 0;
        }

        if ((strcmp(owner[i].upi_id, upi) != 0))
        {
            i++;
        }
        else
        {
            return i + 1;
        }
    }
}

/*transaction function takes amount wants to send
AND check remaing balance should not be less than 1000
if condition get setisfied.
Then goes for pin check
And at last save history by save_history() function*/
int transaction(int i, int j)
{
    printf("\n--------------------------\n");

    int amount;
    printf("Enter amount you wants to send : ");
    scanf("%d", &amount);

    if ((owner[i].balance - amount) < 1000)
    {
        printf("\n--------------------------\n");
        printf("\nThe balance is insufficient for the specific withdrawal\n");
        printf("\n--------------------------\n");
        return 0;
    }
    else
    {
        int p;
        p = pin_check(i);

        if (p == 1)
        {
            save_history(i, j, amount);
            printf("\n--------------------------\n");
            printf("Transection successful!!");
            printf("\n--------------------------\n");
            return amount;
        }
        else
        {
            return 0;
        }
    }
}

/*Getting info about that by which mode user wants transection.
Modes like upi, or account number.
Then deduct amount from the sender account
And add amount in the reciever account */
int mode()
{
    printf("\n--------------------------\n");

    int m;
    printf("Enter mode of transaction 0(UPI), 1(Bank) and 3(exit) : ");
    scanf("%d", &m);

    printf("\n--------------------------\n");

    int i, j;
    switch (m)
    {
    case 0:
        printf("Enter your UPI id :->");

        i = upi_sender();

        if (i == 0)
        {
            return 0;
        }

        printf("Enter UPI id of receiver :->");

        j = upi_receiver();

        if (j == 0)
        {
            return 0;
        }

        int t;
        t = transaction(i - 1, j - 1);

        if (t == 0)
        {
            return 0;
        }

        owner[i - 1].balance = owner[i - 1].balance - t;

        owner[j - 1].balance = owner[j - 1].balance + t;

        printf("\n******UPDATED STATUS : \n");

        bank_details(i - 1);

        break;

    case 1:
        printf("Enter your Account number :-> ");

        i = account_check();

        if (i == 0)
        {
            return 0;
        }

        printf("Enter receiver Account number:->");

        j = reviever_account_check();

        if (j == 0)
        {
            return 0;
        }

        t = transaction(i - 1, j - 1);

        if (t == 0)
        {
            return 0;
        }

        owner[i - 1].balance = owner[i - 1].balance - t;

        owner[j - 1].balance = owner[j - 1].balance + t;

        printf("\n******UPDATED STATUS : \n");

        bank_details(i - 1);

        break;

    case 3:
        break;
    default:
        printf("\n--------------------------\n");
        printf("Entered invalid option!!");
        printf("\n--------------------------\n");
        break;
    }
    return 0;
}

/*This function is for the printing the transaction history that
the perticular owner have.
mainly goes for the upi id's*/
int upi_history()
{
    int t;
    t = upi_sender();

    if (t == 0)
    {
        return 0;
    }

    t -= 1;

    printf("\n--------------------------\n");
    printf("TRANSACTION HISTORY :->");
    printf("\n--------------------------\n");

    int m = 0;
    while ((strcmp(history[t][m].sender_accn, "\0") != 0))
    {
        printf("UPI :\n%s\n\nTO\n\nUPI :\n%s\n\nAmount :\n%d\n", history[t][m].sender_upi_id, history[t][m].reciever_upi_id, history[t][m].money);

        if ((strcmp(history[t][m].reciever_upi_id, history[t][m].sender_upi_id) == 0))
        {
            printf("####SELF####\n");
        }
        printf("\n--------------------------\n");
        m++;
    }

    printf("\n--------------------------\n");
    printf("END!!");
    printf("\n--------------------------\n");
    return 1;
}

/*This function is for the printing the transaction history that
the perticular owner have.
mainly goes for the account number*/
int account_histroy()
{
    int t;
    t = account_check();

    if (t == 0)
    {
        return 0;
    }

    t -= 1;

    printf("\n--------------------------\n");
    printf("TRANSACTION HISTORY :->");
    printf("\n--------------------------\n");

    int m = 0;
    while ((strcmp(history[t][m].sender_accn, "\0") != 0))
    {
        printf("Account Number :\n%s\n\nTO\n\nAccount Number :\n%s\n\nAmount :\n%d\n", history[t][m].sender_accn, history[t][m].reciever_accn, history[t][m].money);

        if ((strcmp(history[t][m].reciever_upi_id, history[t][m].sender_upi_id) == 0))
        {
            printf("####SELF####\n");
        }
        printf("\n--------------------------\n");
        m++;
    }

    printf("\n--------------------------\n");
    printf("END!!");
    printf("\n--------------------------\n");
    return 1;
}

/*Getting info about that by which mode user wants transection history.
Modes like upi, or account number.*/
int history_mode()
{
    printf("\n--------------------------\n");

    int mode;
    printf("Enter 0(upi); 1(account number); or 2(exit) : ");
    scanf("%d", &mode);

    int d;
    switch (mode)
    {
    case 0:
        d = upi_history();

        if (d == 0)
        {
            return 0;
        }

        break;
    case 1:
        d = account_histroy();

        if (d == 0)
        {
            return 0;
        }

        break;
    case 2:
        break;
    default:
        printf("\n--------------------------\n");
        printf("Entered invalid option!!");
        printf("\n--------------------------\n");
        break;
    }
    return 0;
}

/*function for changes in name of the account holder*/
int name_change(int c)
{
    printf("\n--------------------------\n");

    char new_name[20];
    printf("Enter changes in Name : ");
    scanf("%s", &new_name);

    int j = 0;
    while (new_name[j] != '\0')
    {
        if (new_name[j] >= 'A' && new_name[j] <= 'Z' || new_name[j] >= 'a' && new_name[j] <= 'z')
        {
            j++;
        }
        else
        {
            printf("Entered invalid character in name..");
            printf("\n--------------------------\n");
            return 0;
        }
    }

    printf("\n--------------------------\n");

    char conf_name_change[20];
    printf("Enter confirm changes in name : ");
    scanf("%s", &conf_name_change);

    if (strcmp(new_name, conf_name_change) != 0)
    {
        printf("\n--------------------------\n");
        printf("Changes doesn't match...");
        printf("\n--------------------------\n");
        return 0;
    }

    int p;
    p = pin_check(c);

    if (p == 0)
    {
        return 0;
    }

    strcpy(owner[c].name, conf_name_change);

    printf("\n--------------------------\n");
    printf("Changes are done sucessfully!!");
    printf("\n--------------------------\n");
    printf("\n******UPDATED STATUS : \n");
    printf("\n--------------------------\n");

    bank_details(c);

    printf("\n--------------------------\n");
    return 1;
}

/*function for changes in cotact number of the account holder*/
int contact_number_change(int c)
{
    printf("\n--------------------------\n");

    char new_contact_number[11];
    printf("Enter changes in Contact Number : ");
    scanf("%s", &new_contact_number);

    printf("\n--------------------------\n");

    if (strlen(new_contact_number) != 10)
    {
        printf("Contact Numbers should be 10 digit...");
        printf("\n--------------------------\n");
        return 0;
    }

    int j = 0;
    while (new_contact_number[j] != '\0')
    {
        if (new_contact_number[j] >= '0' && new_contact_number[j] <= '9')
        {
            j++;
        }
        else
        {
            printf("Entered invalid input integer....");
            printf("\n--------------------------\n");
            return 0;
        }
    }

    char conf_new_contact_number[11];
    printf("Enter confirm changes in Contact Number : ");
    scanf("%s", &conf_new_contact_number);

    if ((strcmp(new_contact_number, conf_new_contact_number)) != 0)
    {
        printf("Changes doesn't match!!");
        return 0;
    }

    int p;
    p = pin_check(c);

    if (p == 0)
    {
        return 0;
    }

    strcpy(owner[c].contactno, conf_new_contact_number);

    printf("\n--------------------------\n");
    printf("Changes are done sucessfully!!");
    printf("\n--------------------------\n");
    printf("Updated Contact number : %s", owner[c].contactno);
    printf("\n--------------------------\n");
    printf("\n******UPDATED STATUS : \n");
    printf("\n--------------------------\n");

    bank_details(c);

    printf("\n--------------------------\n");
    return 1;
}

/*function for changes in pin of the account holder*/
int PIN_change(int c)
{
    printf("\n--------------------------\n");

    char new_pin[11];
    printf("Enter changes in PIN : ");
    scanf("%s", &new_pin);

    int len;
    len = strlen(new_pin);

    if (len > 6 && len < 4)
    {
        printf("PIN should be 4 to 6 digit...");
        return 0;
    }

    int j = 0;
    while (new_pin[j] != '\0')
    {
        if (new_pin[j] <= '9' && new_pin[j] >= '0')
        {
            j++;
        }
        else
        {
            printf("Entered invalid input integer....");
            printf("\n--------------------------\n");
            return 0;
        }
    }

    printf("\n--------------------------\n");

    char conf_new_pin[8];
    printf("Enter confirm changes in pin : ");
    scanf("%s", &conf_new_pin);

    if (strcmp(new_pin, conf_new_pin) != 0)
    {
        printf("Changes doesnot match");
        return 0;
    }

    char z[9] = "z", A[9] = "A";

    strcat(z, conf_new_pin);

    strcat(z, A);

    char encrypted[9];
    cipher_extended_encryption(z, encrypted);

    strcpy(owner[c].p.pin, encrypted);

    printf("\n--------------------------\n");
    printf("Changes are done sucessfully!!");
    printf("\n--------------------------\n");
    printf("\n******UPDATED STATUS : \n");
    printf("\n--------------------------\n");

    bank_details(c);

    printf("\n--------------------------\n");
    return 1;
}

/*ask user in which part user wants changes*/
int changes_suggestion()
{
    printf("\n--------------------------\n");

    int change;
    printf("\nEnter 0(To change name); 1(To change contact number); 2(To changer PIN); OR 3(exit) : ");
    scanf("%d", &change);

    int c, i;

    switch (change)
    {
    case 0:
        i = account_check();

        if (i == 0)
        {
            break;
        }

        c = name_change(i - 1);

        if (c == 0)
        {
            break;
        }

        break;
    case 1:
        i = account_check();

        if (i == 0)
        {
            break;
        }

        c = contact_number_change(i - 1);

        if (c == 0)
        {
            break;
        }

        break;
    case 2:
        i = account_check();

        if (i == 0)
        {
            break;
        }

        c = PIN_change(i - 1);

        if (c == 0)
        {
            break;
        }

        break;
    case 3:
        return 0;
    default:
        printf("\n--------------------------\n");
        printf("Entered invalid option!!");
        printf("\n--------------------------\n");
        break;
    }
    return 1;
}

int main()
{
    owner[0] = (struct account){"Mr. Rohit", "1", "ab1234", "9876543210", 12346, "rohit1@upi", {"5HDmE6Cb"}};
    owner[1] = (struct account){"Mr. Deepak", "2", "ab1235", "9876545210", 9876, "deepak2@upi", {"8JUw?^da"}};
    owner[2] = (struct account){"Mr. Rohan", "3", "ab1236", "4566543210", 45678, "rohan3@upi", {";Lf69;:`"}};
    owner[3] = (struct account){"Mrs. Kamlesh", "4", "ab1237", "9885543210", 5258, "kamlesh4@upi", {">Nw@3c[_"}};
    owner[4] = (struct account){"Miss. Preeti", "5", "ab1238", "9802543210", 3345, "preeti5@upi", {"AP=Jx@1^"}};

    while (true)
    {
        int choice;
        printf("\nEnter 0(bank details); 1(credit); 2(debit); 3(transfer money); 4(history); 5(To make changes) OR 6(exit): ");
        scanf("%d", &choice);

        int i, j;

        switch (choice)
        {
        case 0:
            i = account_check();

            if (i == 0)
            {
                break;
            }

            break;

        case 1:
            i = account_check();

            if (i == 0)
            {
                break;
            }

            //  (i - 1) for the the 1st owner i gets to be 0 and code make it terminate
            owner[i - 1].balance = credit(i - 1);

            printf("\n******UPDATED STATUS : \n");

            bank_details(i - 1);

            break;

        case 2:
            i = account_check();

            if (i == 0)
            {
                break;
            }

            owner[i - 1].balance = debit(i - 1);

            printf("\n******UPDATED STATUS : \n");

            bank_details(i - 1);

            break;

        case 3:
            mode();

            break;

        case 4:
            i = history_mode();

            if (i == 0)
            {
                break;
            }

            break;

        case 5:
            i = changes_suggestion();

            if (i == 0)
            {
                break;
            }

            break;
        case 6:
            return 0;
        default:
            printf("\n--------------------------\n");
            printf("Entered invalid option!!");
            printf("\n--------------------------\n");
            break;
        }
    }
    return 0;
}
