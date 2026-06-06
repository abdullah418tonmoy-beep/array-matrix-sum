#include<stdio.h>

int main()
{
    int i, j, row, col;
    int matrix1[100][100], matrix2[100][100], sum[100][100];

    printf("Enter number of rows: ");
    scanf("%d", &row);

    printf("Enter number of columns: ");
    scanf("%d", &col);

    printf("\nEnter %d elements for First Matrix:\n", row * col);

    for(i = 0; i < row; i++)
    {
        for(j = 0; j < col; j++)
        {
            printf("matrix1[%d][%d] = ", i, j);
            scanf("%d", &matrix1[i][j]);
        }
    }

    printf("\nEnter %d elements for Second Matrix:\n", row * col);

    for(i = 0; i < row; i++)
    {
        for(j = 0; j < col; j++)
        {
            printf("matrix2[%d][%d] = ", i, j);
            scanf("%d", &matrix2[i][j]);
        }
    }

    for(i = 0; i < row; i++)
    {
        for(j = 0; j < col; j++)
        {
            sum[i][j] = matrix1[i][j] + matrix2[i][j];
        }
    }

    printf("\nMatrix Addition:\n\n");

    for(i = 0; i < row; i++)
    {
        for(j = 0; j < col; j++)
            printf("%4d", matrix1[i][j]);

        if(i == row / 2)
            printf("   +   ");
        else
            printf("       ");

        for(j = 0; j < col; j++)
            printf("%4d", matrix2[i][j]);

        if(i == row / 2)
            printf("   =   ");
        else
            printf("       ");

        for(j = 0; j < col; j++)
            printf("%4d", sum[i][j]);

        printf("\n");
    }

    return 0;
}
