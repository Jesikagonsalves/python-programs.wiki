
###  Write a function that removes all duplicates from a list while maintaining the order of elements. 

def duplicate(list):
 
    list=[1,1,3,2,3,4,5]

    result=[]

    for i in list:

        if i not in result:

            result.append(i)

    print(result)

duplicate([])


### Given a list of integers, write a program to move all zeros to the end without changing the order of non-zero elements. 

def move_zeros_to_end(list):

    non_zero=[]

    zero=[]

    for num in list:

        if num!=0:
            non_zero.append(num)
        else:
            zero.append(num)
    result=non_zero+zero
    return result           
list=[1,2,0,3,0,5,0,7]

new_list=move_zeros_to_end(list)

print(new_list)




