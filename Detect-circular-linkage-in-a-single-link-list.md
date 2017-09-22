## Spec
Given a single-link list, detect if there is a circular linkage.

## Thought
I look up what is a circular linkage which is defined if the last node is not pointing to null, it's a circular link.  First thought is to check whether the last node is pointing to null.  This idea requires the list class offer access to last node.

Second thought is to traverse from beginning towards end and if it doesn't end after going through length of list, it's a circular link.  This idea requires the list idea to keep track of number of nodes in the list.

Finally, I google and the classic solution is to use two pointers where one move forward one node at a time, the other one moves two node at a time.  And if the two pointers ever meet at one node, it's a circular link.  Here is a explanation by [Umair](http://umairsaeed.com/blog/2011/06/23/finding-the-start-of-a-loop-in-a-circular-linked-list/).

## C#
    public class DetectCircularLinkList
    {
        public DetectCircularLinkList()
        {
            return;
        }

        public bool IsCircular(Node<int> node)
        {
            if (node == null)
            {
                return false;
            }

            Node<int> slowMove = node;
            Node<int> fastMove = node;
            bool isCircular = false;
            while (slowMove.Next != null && fastMove.Next != null && fastMove.Next.Next != null)
            {
                fastMove = fastMove.Next.Next;
                slowMove = slowMove.Next;
                if (slowMove == fastMove)
                {
                    isCircular = true;
                    break;
                }
            }

            return isCircular;
        }
    }

    public class Node<T>
    {
        public Node(T obj)
        {
            this.Next = null;
            this.Val = obj;

            return;
        }

        public Node(Node<T> lastNode, T obj)
            : this(obj)
        {
            if (lastNode == null)
            {
                throw new ArgumentException("Current node is null; can not add next node.", "lastNode");
            }

            lastNode.Next = this;

            return;
        }

        public Node<T> Next { get; set; }
        public T Val { get; set; }
    }



## Project

[DetectCircularLinkList](https://github.com/AddyWChi/Exercise/tree/master/ConsoleApp/DetectCircularLinkList)