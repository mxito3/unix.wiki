                                                    #  shell
## 一. shell执行方式
  ### 1. 可执行文件
  ### 2. /bin/bash file.sh
## 二. 变量
  ### 1. 命名：
        变量名和等号之间不能有空格
## 三.传递参数
  ### 1. 传递的第i个参数为$i
  ### 2. 特殊字符
      $#	传递到脚本的参数个数
      $*	以一个单字符串显示所有向脚本传递的参数。
      $$	脚本运行的当前进程ID号
      $!	后台运行的最后一个进程的ID号
      $@	与$*相同，但是使用时加引号，并在引号中返回每个参数。
      $-	显示Shell使用的当前选项，与set命令功能相同。
      $?	显示最后命令的退出状态。0表示没有错误，其他任何值表明有错误
## 四. 数组
  ### 1. 只支持一维数组
  ### 2. 定义
        array_name=(value1 ... valuen)
  ### 3. 读取数组的值
        ${array_name[index]}
  ### 4. 获取所有元素*/@
        ${array_name[*]}
        ${array_name[@]}
  ### 5. 获取数组长度
        ${#array_name[*]}
## 五. 基本运算符
  ### 1. 原生shell不支持算数运算，一般用expr/awk
         eg:echo `expr 1 + 2`(操作数之间有空格)
            val=`expr $a \* $b`
             echo "a * b : $val"
  ### 2. 算数运算符
         [ $a == $b ] 比较两个数字是否相等，返回true/false([]中间必须有一对空格)
        
  ### 3. 关系运算符(不支持字符串，除非字符串的值是数字)
         -eq	检测两个数是否相等，相等返回 true。	[ $a -eq $b ] 返回 false。
         -ne	检测两个数是否不相等，不相等返回 true。	[ $a -ne $b ] 返回 true。
         -gt	检测左边的数是否大于右边的，如果是，则返回 true。	[ $a -gt $b ] 返回 false。
         -lt	检测左边的数是否小于右边的，如果是，则返回 true。	[ $a -lt $b ] 返回 true。
         -ge	检测左边的数是否大于等于右边的，如果是，则返回 true。	[ $a -ge $b ] 返回 false。
         -le	检测左边的数是否小于等于右边的，如果是，则返回 true。	[ $a -le $b ] 返回 true。
  ### 4. 布尔运算符
         !	非运算，表达式为 true 则返回 false，否则返回 true。	[ ! false ] 返回 true。\n\t
         -o	或运算，有一个表达式为 true 则返回 true。	[ $a -lt 20 -o $b -gt 100 ] 返回 true。
         -a	与运算，两个表达式都为 true 才返回 true。	[ $a -lt 20 -a $b -gt 100 ] 返回 false。
  ### 5.逻辑运算符
         &&	逻辑的 AND	[[ $a -lt 100 && $b -gt 100 ]] 返回 false
         ||	逻辑的 OR	[[ $a -lt 100 || $b -gt 100 ]] 返回 true
  ### 6.字符串运算符
         =	检测两个字符串是否相等，相等返回 true。	[ $a = $b ] 返回 false。
         !=	检测两个字符串是否相等，不相等返回 true。	[ $a != $b ] 返回 true。
         -z	检测字符串长度是否为0，为0返回 true。	[ -z $a ] 返回 false。
         -n	检测字符串长度是否为0，不为0返回 true。	[ -n $a ] 返回 true。
         str	检测字符串是否为空，不为空返回 true。	[ $a ] 返回 true。 
## 六.其他东西
         1.换行：echo -e "\n"  //必须有\n
         2.if
           if condition
           then
               condition1
           elif 
               condition2
           fi
           注意：if里面关于变量值的判断加$,==判断两个值是否相等，==两边要求有空格
           3.执行算数运算
           `expr $num +1`
           4.执行表达式
           $(cat library|wc -l) 
           5.输出匹配的行的行号(grep -n)
             cat library|grep -n ^content
           6.替换文件某一行
            $num=14
            sed "$num c $he" library library文件的第十四行









  

